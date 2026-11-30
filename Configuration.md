# Configuration

Cléa se règle avec des variables d'environnement. Avec Docker, elles se trouvent dans la partie `environment:` du service `app` de ton `docker-compose.yml`, ou dans le fichier `.env` à côté. Après une modification, relance Cléa :

```bash
docker compose up -d
```

## En un coup d'œil

| Variable | Obligatoire | Valeur par défaut | Rôle |
|---|---|---|---|
| `DATABASE_URL` | oui | aucune | adresse de la base PostgreSQL |
| `APP_SECRET_KEY` | oui, ou `APP_KEY_FILE` | aucune | clé maîtresse |
| `APP_KEY_FILE` | oui, ou `APP_SECRET_KEY` | aucune | fichier qui contient la clé maîtresse |
| `SECURE_COOKIES` | non | `false` | cookie de session seulement en HTTPS |
| `TRUST_PROXY` | non | `false` | lire l'adresse IP réelle derrière un reverse proxy |
| `SESSION_DURATION_HOURS` | non | `24` | durée d'une session, en heures (de 1 à 168) |
| `INVITATION_DURATION_HOURS` | non | `72` | durée de validité d'une invitation, en heures (de 1 à 336) |
| `BACKUP_DIR` | non | aucune (sauvegardes désactivées) | dossier des sauvegardes chiffrées |

`POSTGRES_PASSWORD` n'est pas lue par Cléa : elle sert seulement au `docker-compose.yml`, pour créer la base et construire `DATABASE_URL`.

## Base de données

### `DATABASE_URL`

L'adresse de connexion à PostgreSQL, sous la forme `postgres://utilisateur:motdepasse@hôte:port/base`. Avec le `docker-compose.yml` de la page [Installation](Installation), elle est déjà construite : `postgres://clea:${POSTGRES_PASSWORD}@db:5432/clea`. Sans elle, Cléa refuse de démarrer.

Au démarrage, Cléa met la base à jour toute seule.

## Clé maîtresse

La clé maîtresse enferme les clés de chiffrement de chaque organisation. Tout ce qu'il faut savoir sur elle (la garder, en changer, la récupérer) est dans [Chiffrement](Chiffrement). Ici, seulement comment la donner à Cléa.

### `APP_SECRET_KEY`

La clé elle-même, en caractères hexadécimaux : au moins 64 caractères (`openssl rand -hex 32`), 128 conseillés (`openssl rand -hex 64`). Si elle est absente, trop courte ou contient autre chose que des caractères hexadécimaux, Cléa refuse de démarrer, sans jamais afficher la clé dans le message d'erreur.

### `APP_KEY_FILE`

Le chemin d'un fichier qui contient la clé, à la place de `APP_SECRET_KEY`. Les espaces et les retours à la ligne autour de la clé sont ignorés. Si les deux variables sont présentes, **`APP_KEY_FILE` l'emporte**.

C'est utile pour ne pas laisser la clé dans les variables du conteneur, visibles par exemple avec `docker inspect`. Avec Docker Compose, tu peux passer par un secret :

```yaml
services:
  app:
    environment:
      APP_KEY_FILE: /run/secrets/clea_key
    secrets:
      - clea_key

secrets:
  clea_key:
    file: ./cle-maitresse.txt
```

Dans ce cas, retire `APP_SECRET_KEY` du `docker-compose.yml` et du `.env`. Le fichier est partagé avec le conteneur en gardant ses droits, et Cléa y tourne avec l'utilisateur `65532` (pas root) : donne-lui le fichier, en lecture seule, et à lui seul.

```bash
sudo chown 65532 cle-maitresse.txt
sudo chmod 400 cle-maitresse.txt
```

Ne remplace jamais la clé directement, par aucune des deux variables : Cléa ne pourrait plus ouvrir les données chiffrées et refuserait de démarrer. Pour en changer, voir [Chiffrement](Chiffrement).

## Réseau et sécurité

### `SECURE_COOKIES`

Mets `true` en production. Le cookie de session n'est alors envoyé que sur une connexion HTTPS, il ne peut pas être intercepté en clair. Avec `true` et sans HTTPS, la connexion à Cléa ne fonctionne pas : c'est voulu.

### `TRUST_PROXY`

Cléa limite les tentatives de connexion par adresse IP. Derrière un reverse proxy, toutes les connexions semblent venir du proxy : avec `TRUST_PROXY` à `true`, Cléa lit l'adresse réelle du visiteur dans l'en-tête `X-Forwarded-For` ajouté par le proxy.

Ne l'active que si **les deux conditions** sont réunies :

- Cléa n'est joignable que par ton proxy (le port limité à `127.0.0.1`, comme dans [Installation](Installation)). Sinon, n'importe qui pourrait envoyer un faux en-tête et contourner la limite.
- Il n'y a qu'**un seul** proxy devant Cléa. Cléa prend la dernière adresse de l'en-tête, celle ajoutée par le proxy le plus proche. Derrière deux proxys (par exemple un CDN puis Caddy), elle verrait l'adresse du premier proxy, et la limite serait partagée par tous les visiteurs.

## Durées

### `SESSION_DURATION_HOURS`

Combien de temps une personne reste connectée, à partir de sa connexion, sans avoir à se reconnecter, en heures. Par défaut `24`, et de 1 à 168 heures (7 jours). Une valeur plus courte est plus sûre sur des postes sensibles.

### `INVITATION_DURATION_HOURS`

Combien de temps un lien d'invitation (créé depuis **Équipe**) reste valable, en heures. Par défaut `72`, et de 1 à 336 heures (14 jours). Passé ce délai, il faut en créer un nouveau.

Pour ces deux variables, indique un nombre entier d'heures. Si la valeur n'est pas un nombre ou sort des limites, **Cléa refuse de démarrer** et dit quelle variable corriger.

Ce sont les valeurs par défaut de l'instance. Le propriétaire d'une organisation peut choisir d'autres durées, dans les mêmes limites, depuis la page **Administration** de Cléa.

## Sauvegardes

### `BACKUP_DIR`

Le dossier où Cléa écrit ses sauvegardes chiffrées. Sans cette variable (ou si elle est vide), les sauvegardes sont désactivées et la page **Sauvegardes** le signale. Dans le conteneur, utilise `/app/backups` avec le volume `backups`, comme dans [Installation](Installation). Le reste se règle dans l'app : voir [Sauvegardes](Sauvegardes).
