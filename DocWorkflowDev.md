# Workflow de déploiement LLIO DEV

## 1. Rôle du workflow

Ce workflow sert à déployer automatiquement l’application **GestionnaireHoraire** sur le serveur de développement.

L’application est composée de deux parties :

| Partie | Rôle |
|---|---|
| API | Backend développé en Go |
| Frontend | Interface web développée avec Svelte et compilée avec Node.js / npm |

Le but du workflow est d’éviter de faire le déploiement à la main sur le serveur.

En gros  le workflow fait ces étapes :

1. Il se connecte au serveur DEV avec SSH.
2. Il prépare une copie fraîche du projet.
3. Il crée un fichier de configuration pour le backup MariaDB.
4. Il lance le script de backup.
5. Il arrête les services de l’application.
6. Il remplace l’ancien projet par la nouvelle version.
7. Il configure et compile l’API.
8. Il configure et compile le frontend.
9. Il redémarre les services.
10. Il vérifie si les services sont bien actifs.

---

## 2. Déclenchement du workflow

Le workflow commence avec cette configuration :

```yml
name: Deployer LLIO DEV

on:
  push:
    branches:
      - main
  workflow_dispatch:
```

Le workflow peut être lancé de deux façons :

| Déclencheur | Rôle |
|---|---|
| `push` sur `main` | Lance automatiquement le déploiement quand du code est envoyé sur la branche `main` |
| `workflow_dispatch` | Permet de lancer le workflow manuellement depuis l’onglet **Actions** de GitHub |

Le `workflow_dispatch` est pratique pour tester le workflow ou pour relancer un déploiement

---

## 3. Connexion au serveur avec SSH

Le workflow utilise l’action `appleboy/ssh-action` :

```yml
jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Deploy Full Application
        uses: appleboy/ssh-action@v0.1.2
        with:
          host: ${{ secrets.DEV_SSH_HOST }}
          key: ${{ secrets.DEV_SSH_KEY }}
          username: ${{ secrets.SSH_USERNAME }}
          debug: true
```

Cette action permet à GitHub Actions de se connecter au serveur DEV en SSH.

Les informations de connexion sont dans des **secrets GitHub** :

| Secret | Rôle |
|---|---|
| `DEV_SSH_HOST` | Adresse du serveur DEV |
| `DEV_SSH_KEY` | Clé SSH privée utilisée pour se connecter au serveur |
| `SSH_USERNAME` | Utilisateur SSH utilisé par GitHub Actions |

Les secrets servent à ne pas écrire les informations sensibles directement dans le fichier du workflow.

Exemple :

```yml
${{ secrets.DEV_SSH_KEY }}
```

 GitHub va remplacer cette valeur par la vraie clé SSH au moment de l’exécution.

---

## 4. Début du script

Le script commence avec :

```bash
set -e
echo "Starting deployment process..."
echo "Preparing backup using fresh repo..."
```

`set -e` fait arrêter le script si une commande échoue.

Les `echo` servent à afficher des messages dans les logs GitHub Actions.  


---

## 5. Préparation du dossier temporaire

Le workflow prépare un dossier temporaire appelé `backup-temp` :

```bash
cd /root
rm -rf /root/backup-temp
git clone https://github.com/ecoleduweb/GestionnaireHoraire.git backup-temp
```

Le workflow va dans le dossier `/root`.

Ensuite, il supprime l’ancien dossier temporaire s’il existe déjà :

```bash
rm -rf /root/backup-temp
```

Puis il clone une nouvelle copie du repository GitHub dans :

```bash
/root/backup-temp
```

Ce dossier temporaire sert à deux choses :

1. Récupérer le script de backup MariaDB.
2. Copier ensuite la nouvelle version du projet dans le dossier final.

---

## 6. Création du fichier `db.config`

Avant de lancer le backup, le workflow crée le fichier `db.config` :

```bash
cat > /root/backup-temp/docs/Backup/db.config <<EOF
DB_USER="${{ secrets.DB_USER }}"
DB_PASS="${{ secrets.DB_PASSWORD }}"
DB_NAME="${{ secrets.DB_NAME_RUN }}"

DB_HOST="${{ secrets.DB_HOST }}"
DB_PORT="${{ secrets.DB_PORT }}"

BACKUP_DIR="/var/backups/mariadb"
RETENTION_DAYS=365
EOF
```

Ce fichier est utilisé par le script `backup.sh`.

Il contient les informations nécessaires pour se connecter à MariaDB et faire une sauvegarde de la base de données.

Les valeurs sensibles viennent des secrets GitHub :

| Secret | Variable créée dans `db.config` | Rôle |
|---|---|---|
| `DB_USER` | `DB_USER` | Utilisateur de la base de données |
| `DB_PASSWORD` | `DB_PASS` | Mot de passe de la base de données |
| `DB_NAME_RUN` | `DB_NAME` | Nom de la base à sauvegarder |
| `DB_HOST` | `DB_HOST` | Adresse du serveur de base de données |
| `DB_PORT` | `DB_PORT` | Port de la base de données |

Le dossier des backups est configuré ici :

```bash
BACKUP_DIR="/var/backups/mariadb"
```

Les backups sont gardés pendant 365 jours :

```bash
RETENTION_DAYS=365
```

---

## 7. Lancement du backup MariaDB

Avant de lancer le backup, le workflow donne les permissions nécessaires :

```bash
chmod 600 /root/backup-temp/docs/Backup/db.config
chmod +x /root/backup-temp/docs/Backup/backup.sh
```

`chmod 600` limite l’accès au fichier `db.config`.

`chmod +x` rend le script `backup.sh` exécutable.

Ensuite, le workflow lance le backup :

```bash
echo "Running backup..."
/root/backup-temp/docs/Backup/backup.sh
```

À cette étape le script `backup.sh` crée une sauvegarde de la base MariaDB dans le dossier configuré.

---

## 8. Arrêt des services

Avant de remplacer les fichiers de l’application le workflow arrête les services :

```bash
echo "Stopping services..."
sudo systemctl stop llio-api.service || echo "API service not running"
sudo systemctl stop llio-frontend.service || echo "Frontend service not running"
```

Les services arrêtés sont :

| Service | Rôle |
|---|---|
| `llio-api.service` | Service de l’API Go |
| `llio-frontend.service` | Service du frontend Svelte |

On arrête les services pour éviter de remplacer les fichiers pendant que l’application est en train de fonctionner.

Le `|| echo` sert à afficher un message si le service n’était pas déjà lancé.

---

## 9. Remplacement du projet

Après le backup et l’arrêt des services le workflow remplace l’ancienne version du projet :

```bash
echo "Refreshing project directory..."
cd /root/ProjetLLIO2025
rm -rf GestionnaireHoraire

echo "Copying project from backup-temp..."
rm -rf /root/ProjetLLIO2025/GestionnaireHoraire
cp -r /root/backup-temp /root/ProjetLLIO2025/GestionnaireHoraire
```

Le dossier final du projet est :

```bash
/root/ProjetLLIO2025/GestionnaireHoraire
```

Le workflow supprime l’ancienne version, puis copie la nouvelle version depuis :

```bash
/root/backup-temp
```

Après cette étape le serveur contient le nouveau code.

---

## 10. Configuration de l’API

Le workflow va ensuite dans le dossier de l’API :

```bash
cd /root/ProjetLLIO2025/GestionnaireHoraire/API
```

Puis il crée le fichier `.env` de l’API :

```bash
cat > .env << EOF
DB_USER=${{ secrets.DB_USER }}
DB_PASSWORD=${{ secrets.DB_PASSWORD }}
DB_HOST=${{ secrets.DB_HOST }}
DB_PORT=${{ secrets.DB_PORT }}
DB_NAME_RUN=${{ secrets.DB_NAME_RUN }}
DB_NAME_TEST=${{ secrets.DB_NAME_TEST }}
ENV=${{ secrets.ENV }}
AZUREAD_CLIENT_ID=${{ secrets.AZUREAD_CLIENT_ID }}
AZUREAD_CLIENT_SECRET=${{ secrets.AZUREAD_CLIENT_SECRET }}
AZUREAD_CALLBACK_URL=${{ secrets.AZUREAD_CALLBACK_URL }}
SESSION_MAX_AGE=${{ secrets.SESSION_MAX_AGE }}
SESSION_SECRET=${{ secrets.SESSION_SECRET }}
JWT_DURATION=${{ secrets.JWT_DURATION }}
FRONTEND_URL=${{ secrets.FRONTEND_URL }}
ENABLE_TRACING=true
TRACE_URL=https://telemetry.edwrdl.ca/traces
APPLICATION_NAME=API_LLIO_DEV
JWT_SECRET_KEY=${{ secrets.JWT_SECRET_KEY }}
EOF
```

Ce fichier donne à l’API les informations nécessaires pour fonctionner.

Les principales variables servent à :

| Variables | Rôle |
|---|---|
| `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` | Connexion à la base de données |
| `DB_NAME_RUN` | Base utilisée par l’application |
| `DB_NAME_TEST` | Base utilisée pour les tests |
| `ENV` | Environnement utilisé |
| `AZUREAD_CLIENT_ID`, `AZUREAD_CLIENT_SECRET`, `AZUREAD_CALLBACK_URL` | Connexion Azure AD |
| `SESSION_MAX_AGE`, `SESSION_SECRET` | Gestion des sessions |
| `JWT_DURATION`, `JWT_SECRET_KEY` | Gestion des JWT |
| `FRONTEND_URL` | URL du frontend |
| `ENABLE_TRACING`, `TRACE_URL`, `APPLICATION_NAME` | Télémétrie |

Les mots de passe et les clés sont récupérés depuis les secrets GitHub.

---

## 11. Compilation de l’API

L’API est ensuite préparée avec Go :

```bash
echo "Building API..."
/usr/local/go/bin/go mod tidy
/usr/local/go/bin/go build -o app
```

La commande suivante organise les dépendances Go :

```bash
go mod tidy
```

Elle télécharge les dépendances manquantes et nettoie celles qui ne sont plus utilisées.

Ensuite l’API est compilée avec :

```bash
go build -o app
```
---

## 12. Configuration du frontend

Le workflow va ensuite dans le dossier du frontend :

```bash
cd /root/ProjetLLIO2025/GestionnaireHoraire/LLIO2025
```

Puis il crée le fichier `.env` du frontend :

```bash
cat > .env << EOF
VITE_API_BASE_URL=${{ secrets.VITE_API_BASE_URL }}
PUBLIC_ENABLED_TELEMETRY=true
PUBLIC_TRACE_URL=https://telemetry.edwrdl.ca/traces
PUBLIC_APPLICATION_NAME=LLIO_DEV
BASE_PATH=/llio-frontend
EOF
```

Les variables du frontend servent à :

| Variable | Rôle |
|---|---|
| `VITE_API_BASE_URL` | URL utilisée par le frontend pour communiquer avec l’API |
| `PUBLIC_ENABLED_TELEMETRY` | Active la télémétrie côté frontend |
| `PUBLIC_TRACE_URL` | Adresse du serveur de traces |
| `PUBLIC_APPLICATION_NAME` | Nom du frontend dans la télémétrie |
| `BASE_PATH` | Chemin de base du frontend |


---

## 13. Compilation du frontend

Le workflow installe les dépendances du frontend et le compile :

```bash
echo "Building Frontend..."
npm install
npm run build
```

`npm install` installe les dépendances du projet.

`npm run build` compile le frontend .

Après cette étape le frontend est prêt à être servi par le serveur.

---

## 14. Redémarrage des services

Quand l’API et le frontend sont prêts le workflow redémarre les services :

```bash
echo "Starting services..."
sudo systemctl start llio-api || echo "Failed to start API service"
sudo systemctl start llio-frontend || echo "Failed to start Frontend service"
```

---

## 15. Vérification du déploiement

À la fin, le workflow vérifie le statut des services :

```bash
echo "Checking services status..."
sudo systemctl status llio-api --no-pager
sudo systemctl status llio-frontend --no-pager
```

Le statut attendu est :

```text
active (running)
```

Si un service a un problème, on peut voir :

```text
failed
```

ou :

```text
inactive
```

`--no-pager` permet d’afficher le résultat directement dans les logs GitHub Actions.

---
## 16. Conclusion

Ce workflow sert à déployer automatiquement **GestionnaireHoraire** sur le serveur DEV.

Il fait une sauvegarde MariaDB avant de remplacer le projet, puis il compile l’API et le frontend avant de redémarrer les services.
