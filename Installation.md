# Installation

Cléa tourne dans deux conteneurs Docker : l'application et sa base PostgreSQL. Cette page t'emmène d'un serveur vide à un Cléa accessible en HTTPS, avec ton compte créé.

## Ce qu'il te faut

Dans tous les cas :

- Un serveur Linux avec **Docker** et **Docker Compose** (la commande `docker compose`).
- `openssl`, pour générer les secrets.

**Pour tester**, c'est tout : Cléa tourne sur ta machine et s'ouvre sur `http://localhost:8080` (voir l'étape 6).

**En production**, il faut en plus :

- Un **reverse proxy** en HTTPS, indispensable : sans lui, les mots de passe et les données circuleraient en clair. L'exemple plus bas utilise Caddy.
- Un **nom de domaine** qui pointe vers le serveur, par exemple `clea.monentreprise.fr`, conseillé mais pas obligatoire. C'est la façon la plus simple d'avoir un certificat HTTPS reconnu.

Cléa est encore en pré-version : n'y mets pas de données réelles sans avoir lu [Sauvegardes](Sauvegardes) et [Chiffrement](Chiffrement).

## 1. Prépare un dossier

```bash
mkdir -p /opt/clea && cd /opt/clea
```

Tous les fichiers de cette page vont dans ce dossier.

## 2. Crée le fichier `.env`

Il contient les deux secrets de ton installation.

```bash
cat > .env <<EOF
POSTGRES_PASSWORD=$(openssl rand -hex 32)
APP_SECRET_KEY=$(openssl rand -hex 64)
EOF
chmod 600 .env
```

- `POSTGRES_PASSWORD` : le mot de passe de la base. Personne n'a besoin de le connaître, Cléa le lit dans ce fichier.
- `APP_SECRET_KEY` : la **clé maîtresse**. Elle enferme les clés de chiffrement de ton organisation. Il faut au moins 64 caractères hexadécimaux, sinon Cléa refuse de démarrer : c'est ce que donne `openssl rand -hex 32`. La commande ci-dessus, `openssl rand -hex 64`, en donne 128, ce qui est conseillé.

**Garde une copie de la clé maîtresse hors du serveur**, imprimée et rangée dans un endroit sûr. Si le serveur est perdu, la base seule ne suffit pas : sans cette clé (ou la clé de secours), le contenu chiffré est illisible. Ne la change jamais directement dans ce fichier : Cléa ne démarrerait plus. Pour en changer et pour plus d'informations, voir [Chiffrement](Chiffrement).

Tu peux aussi mettre la clé dans un fichier à part et indiquer son chemin avec `APP_KEY_FILE` (voir [Configuration](Configuration)).

## 3. Crée le fichier `docker-compose.yml`

**Version de l'image** : à la ligne `image:` du service `app`, remplace `X.Y.Z` par la dernière version publiée : c'est celle en haut de la page des [releases](https://git.citizenfive.fr/Citizenfive-fr/Clea/releases), sans le `v` (par exemple `0.2.1`). Tant que Cléa est en pré-version, il faut indiquer ce numéro exact, car l'étiquette `latest` n'est pas encore publiée.

```yaml
services:
  db:
    image: postgres:19-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: clea
      POSTGRES_USER: clea
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U clea"]
      interval: 5s
      timeout: 5s
      retries: 5

  app:
    image: git.citizenfive.fr/citizenfive-fr/clea:X.Y.Z
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8080:8080"
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    volumes:
      - backups:/app/backups
    environment:
      DATABASE_URL: postgres://clea:${POSTGRES_PASSWORD}@db:5432/clea
      APP_SECRET_KEY: ${APP_SECRET_KEY}
      SECURE_COOKIES: "true"
      TRUST_PROXY: "true"
      SESSION_DURATION_HOURS: "24"
      INVITATION_DURATION_HOURS: "72"
      BACKUP_DIR: /app/backups

volumes:
  postgres_data:
  backups:
```

Ce que ces lignes font :

- **`127.0.0.1:8080`** : Cléa n'écoute que sur le serveur lui-même. Seul le reverse proxy peut l'atteindre, jamais Internet directement.
- **`read_only`, `cap_drop`, `no-new-privileges`** : le conteneur ne peut ni modifier ses propres fichiers, ni obtenir de droits supplémentaires. L'image elle-même n'a ni shell ni gestionnaire de paquets, et tourne sans être root.

Toutes les variables sont détaillées dans [Configuration](Configuration).

## 4. Vérifie l'image (conseillé)

L'image est signée. Avant de la lancer, tu peux vérifier qu'elle vient bien du projet : voir [Vérifier les téléchargements](Vérifier-les-téléchargements).

## 5. Démarre Cléa

```bash
docker compose up -d
docker compose logs -f app
```

Attends la ligne `Cléa écoute sur http://0.0.0.0:8080`, puis `Ctrl+C` pour quitter les journaux (Cléa continue de tourner). Pour vérifier qu'elle répond :

```bash
curl http://127.0.0.1:8080/api/health
```

Réponse attendue : `{"status":"ok","version":"X.Y.Z"}`, avec ta version.

## 6. Mets-la derrière HTTPS

Exemple avec [Caddy](https://caddyserver.com/) installé sur le serveur. Dans le `Caddyfile` :

```
clea.monentreprise.fr {
    reverse_proxy 127.0.0.1:8080
}
```

Caddy obtient le certificat HTTPS tout seul et transmet l'adresse IP des visiteurs à Cléa. Avec un autre proxy (nginx, Traefik…), il faut le même résultat.

Pour un simple essai sur ta machine, sans HTTPS, mets `SECURE_COOKIES` et `TRUST_PROXY` à `"false"` et ouvre `http://localhost:8080`.

## 7. Premier lancement

Ouvre `https://clea.monentreprise.fr` : Cléa t'envoie sur la page d'installation.

1. Renseigne le nom de ton organisation, ton nom d'utilisateur, ton email et un mot de passe (12 caractères minimum). Ce compte est le **propriétaire** de l'organisation.
2. Cléa affiche ensuite ta **clé de secours**, une seule fois. C'est le double de la clé maîtresse : si tu perds l'une, l'autre permet de tout récupérer. Imprime-la et range-la dans un endroit sûr, **à part de la clé maîtresse**. Cléa ne la conserve pas et ne pourra pas te la redonner.
3. **Crée ensuite un second compte pour le travail de tous les jours**, même si c'est le propriétaire qui va l'utiliser. Le compte propriétaire sert à gérer Cléa elle-même (clé de secours, sauvegardes, équipe et réglages de Cléa) : moins il sert, moins il est exposé. Depuis **Équipe**, invite ce second compte en **administrateur** ou en **membre**, selon ce dont tu as besoin. Seul le propriétaire peut créer des administrateurs. Chaque compte a besoin d'une adresse email unique.

## Et ensuite

- Active la double authentification dans **Mon profil**, sur le compte propriétaire et sur ton compte de tous les jours. Les codes sont calculés en SHA-256.
- Pour l'imposer à toute l'équipe, coche « Rendre la double authentification obligatoire pour toute l'équipe » dans **Administration**, avec le compte propriétaire. Une personne qui ne l'a pas encore activée ne peut alors plus qu'ouvrir **Mon profil** pour le faire.
- Active les [Sauvegardes](Sauvegardes) et copie-les hors du serveur.
- Invite ton équipe depuis **Équipe**.
- Garde Cléa à jour : [Mettre à jour](Mettre-à-jour).
