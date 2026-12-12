# paymybuddy-kubernetes

Déploiement de l'application **PayMyBuddy** (Spring Boot) et de sa base de données **MySQL 8.0** sur un cluster Kubernetes, à l'aide de manifests YAML.

## Architecture

```
Navigateur
    │
    ▼
NodeIP:30081
    │
    ▼
pay-my-buddy-service (NodePort)            namespace : pay-my-buddy
    │
    ▼
Pod pay-my-buddy (Spring Boot, :8080)
    │  jdbc:mysql://mysql-service:3306/db_paymybuddy
    ▼
mysql-service (ClusterIP, :3306)
    │
    ▼
Pod mysql (MySQL 8.0, :3306)
    ├── ConfigMap mysql-init  → /docker-entrypoint-initdb.d (create.sql, data.sql)
    └── PVC mysql-pvc         → /var/lib/mysql
            │
            ▼
        PV mysql-pv (hostPath /data-mysql, 1 Gi)
```

## Contenu du dépôt

| Fichier | Ressource | Rôle |
|---|---|---|
| `namespace.yaml` | Namespace | Crée le namespace `pay-my-buddy` |
| `pay-my-buddy-secrets.yaml` | Secret | Mots de passe MySQL (root, utilisateur) et mot de passe de connexion de l'application |
| `mysql-pv` | PersistentVolume | Volume de 1 Gi en `hostPath` (`/data-mysql`), classe `manual` |
| `mysql-pvc` | PersistentVolumeClaim | Réclame 1 Gi sur la classe `manual` |
| `mysql-init-configmap.yaml` | ConfigMap | Scripts `create.sql` (schéma) et `data.sql` (jeu de données) exécutés au premier démarrage de MySQL |
| `mysql-deployment` | Deployment | MySQL 8.0, stratégie `Recreate`, base `db_paymybuddy`, utilisateur `paymybuddy` |
| `mysql-service.yaml` | Service (ClusterIP) | Expose MySQL dans le cluster sur `mysql-service:3306` |
| `pay-my-buddy-deployment.yaml` | Deployment | Application `birametgod/paymybuddy:v1`, stratégie `RollingUpdate` |
| `pay-my-buddy-service.yaml` | Service (NodePort) | Expose l'application sur le port `30081` des nœuds |

## Prérequis

- Un cluster Kubernetes fonctionnel (minikube, kind, k3s, kubeadm…)
- `kubectl` configuré sur ce cluster
- Les volumes utilisant `hostPath`, le cluster doit idéalement être **mono-nœud** (sinon les données dépendent du nœud sur lequel le pod est planifié)

## Déploiement

> ⚠️ `mysql-pv`, `mysql-pvc` et `mysql-deployment` n'ont pas d'extension `.yaml` : un `kubectl apply -f .` les ignorerait. Appliquez les fichiers explicitement, dans cet ordre :

```bash
# 1. Namespace
kubectl apply -f namespace.yaml

# 2. Secrets
kubectl apply -f pay-my-buddy-secrets.yaml

# 3. Stockage MySQL
kubectl apply -f mysql-pv
kubectl apply -f mysql-pvc

# 4. Base de données
kubectl apply -f mysql-init-configmap.yaml
kubectl apply -f mysql-deployment
kubectl apply -f mysql-service.yaml

# 5. Application
kubectl apply -f pay-my-buddy-deployment.yaml
kubectl apply -f pay-my-buddy-service.yaml
```

## Vérification

```bash
kubectl get all -n pay-my-buddy
kubectl get pv,pvc -n pay-my-buddy

# Logs
kubectl logs -n pay-my-buddy deploy/mysql-deployment
kubectl logs -n pay-my-buddy deploy/pay-my-buddy-deployment -f
```

Le PVC doit être en statut `Bound` et les deux pods en `Running`.

Pour vérifier que la base a bien été initialisée :

```bash
kubectl exec -it -n pay-my-buddy deploy/mysql-deployment -- \
  mysql -u paymybuddy -p db_paymybuddy -e "SHOW TABLES;"
```

Tables attendues : `user`, `bank_account`, `connection`, `transaction`.

## Accès à l'application

L'application est accessible sur le port **30081** de n'importe quel nœud :

```
http://<IP_DU_NOEUD>:30081
```

- IP du nœud : `kubectl get nodes -o wide`
- Avec minikube : `minikube service pay-my-buddy-service -n pay-my-buddy --url`

## Configuration

L'application reçoit sa configuration via les variables d'environnement Spring :

| Variable | Valeur |
|---|---|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://mysql-service:3306/db_paymybuddy` |
| `SPRING_DATASOURCE_USERNAME` | `paymybuddy` |
| `SPRING_DATASOURCE_PASSWORD` | Secret `pay-my-buddy-secrets` / clé `pay_my_buddy_db_password` |

Le mot de passe applicatif (`pay_my_buddy_db_password`) doit être identique à `mysql_password`.

## Notes

- **Initialisation de la base** : les scripts du ConfigMap ne sont exécutés par MySQL que si le répertoire de données est vide. Pour réinitialiser la base, supprimez le contenu de `/data-mysql` sur le nœud.
- **Sécurité** : le fichier `pay-my-buddy-secrets.yaml` contient des mots de passe par défaut en clair (`password`). Changez-les avant tout usage hors environnement de test et évitez de versionner de vrais secrets.

## Nettoyage

```bash
kubectl delete namespace pay-my-buddy
kubectl delete pv mysql-pv   # le PV n'est pas rattaché au namespace
```
