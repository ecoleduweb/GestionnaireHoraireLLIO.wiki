# Script de backup MariaDB

## 1. Rôle du script

Ce script sert à faire une sauvegarde de la base de données MariaDB avant le déploiement de l’application.

Le but est d’avoir une copie de la base de données dans un fichier `.sql.gz`.  
Comme ça, si jamais il y a un problème pendant le déploiement, on a quand même un backup récent.

Le script utilise un fichier de configuration nommé `db.config` pour récupérer les informations de connexion à la base de données.

---

## 2. Chargement de la configuration

Au début, le script récupère le chemin du dossier où il se trouve :

```bash
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
CONFIG_FILE="${SCRIPT_DIR}/db.config"
```

Cette partie permet au script de trouver automatiquement le fichier `db.config`

Ensuite, il vérifie si le fichier existe :

```bash
if [ -f "$CONFIG_FILE" ]; then
    source "$CONFIG_FILE"
else
    echo "ERREUR : Fichier de configuration introuvable : $CONFIG_FILE"
    echo "Veuillez copier db.config.example vers db.config et le configurer."
    exit 1
fi
```

Si le fichier `db.config` existe, il est chargé avec `source`.

Le fichier `db.config` contient les variables utilisées pour se connecter à la base de données.

Exemple :

```bash
DB_USER="utilisateur"
DB_PASS="motdepasse"
DB_NAME="gestionnaire_horaire"
DB_HOST="localhost"
DB_PORT="3306"

BACKUP_DIR="/var/backups/mariadb"
RETENTION_DAYS=365
```

Si le fichier n’existe pas, le script s’arrête avec `exit 1`.

---

## 3. Nom du fichier de backup

Le script crée ensuite un nom de fichier avec la date et l’heure :

```bash
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
FILE_NAME="${BACKUP_DIR}/${DB_NAME}_${TIMESTAMP}.sql.gz"
```

Exemple de fichier généré :

```text
gestionnaire_horaire_20260505_143012.sql.gz
```

Le nom contient :

| Élément | Rôle |
|---|---|
| `DB_NAME` | Nom de la base de données |
| `TIMESTAMP` | Date et heure du backup |
| `.sql.gz` | Fichier SQL compressé |

Cela permet de ne pas écraser les anciens backups.

---

## 4. Création du dossier de backup

Avant de faire la sauvegarde, le script vérifie si le dossier de destination existe :

```bash
if [ ! -d "$BACKUP_DIR" ]; then
    mkdir -p "$BACKUP_DIR"
    chmod 700 "$BACKUP_DIR"
fi
```

Si le dossier n’existe pas, il est créé avec :

```bash
mkdir -p "$BACKUP_DIR"
```

Ensuite, les permissions sont modifiées avec :

```bash
chmod 700 "$BACKUP_DIR"
```

`chmod 700` veut dire que seul le propriétaire du dossier peut y accéder.

---

## 5. Mot de passe MariaDB

Le mot de passe de la base de données est passé temporairement avec cette ligne :

```bash
export MYSQL_PWD="$DB_PASS"
```

Cette méthode permet à `mariadb-dump` d’utiliser le mot de passe sans l’écrire directement dans la commande.

Après le backup, le script enlève cette variable :

```bash
unset MYSQL_PWD
```

Comme ça, le mot de passe ne reste pas disponible après l’exécution du script.

---

## 6. Sauvegarde avec `mariadb-dump`

```bash
mariadb-dump \
  --no-defaults \
  -u "$DB_USER" \
  -h "$DB_HOST" \
  --port="$DB_PORT" \
  --protocol=TCP \
  --single-transaction \
  --routines \
  --triggers \
  --events \
  --databases "$DB_NAME" \
| gzip > "$FILE_NAME"
```

Cette commande fait le backup de la base de données.

`mariadb-dump` exporte la base en SQL.

Ensuite, le résultat est envoyé à `gzip` avec le symbole `|`.

```bash
| gzip > "$FILE_NAME"
```

Donc le script ne crée pas un simple fichier `.sql`, mais un fichier compressé `.sql.gz`.

---

## 7. Options utilisées dans `mariadb-dump`

| Option | Description |
|---|---|
| `--no-defaults` | Ignore les fichiers de configuration MariaDB du serveur |
| `-u "$DB_USER"` | Utilise l’utilisateur de la base de données |
| `-h "$DB_HOST"` | Utilise l’adresse du serveur de base de données |
| `--port="$DB_PORT"` | Utilise le port MariaDB |
| `--protocol=TCP` | Force la connexion en TCP |
| `--single-transaction` | Fait le backup dans une transaction |
| `--routines` | Sauvegarde aussi les procédures et fonctions |
| `--triggers` | Sauvegarde aussi les triggers |
| `--events` | Sauvegarde aussi les événements |
| `--databases "$DB_NAME"` | Indique quelle base doit être sauvegardée |

---

## 8. Suppression des anciens backups

À la fin, le script supprime les anciens fichiers de backup :

```bash
find "$BACKUP_DIR" -type f -name "${DB_NAME}_*.sql.gz" -mtime +"$RETENTION_DAYS" -delete
```

Cette commande cherche les fichiers qui ont ce format :

```text
nom_de_la_base_*.sql.gz
```

Puis elle supprime ceux qui sont plus vieux que la valeur de `RETENTION_DAYS`.

Exemple :

```bash
RETENTION_DAYS=365
```

Dans ce cas, les backups de plus de 365 jours sont supprimés (voir le dossier db.config).

---

## 9. Messages affichés

Le script affiche aussi des messages pour suivre ce qui se passe :

```bash
echo "[$(date +'%Y-%m-%d %H:%M:%S')] Démarrage backup : $DB_NAME"
```

Ce message indique le début du backup.

```bash
echo "[$(date +'%Y-%m-%d %H:%M:%S')] Succès : $FILE_NAME"
```

Ce message indique que le backup a été créé.

```bash
echo "[$(date +'%Y-%m-%d %H:%M:%S')] Terminé."
```

Ce message indique que le script est terminé.

---
## 10. Conclusion

Ce script permet de sauvegarder automatiquement une base de données MariaDB dans un fichier compressé.

Il utilise `db.config` pour récupérer les informations de connexion, `mariadb-dump` pour exporter la base, `gzip` pour compresser le fichier et `find` pour supprimer les vieux backups.
