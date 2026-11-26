# Mettre à jour

Les nouvelles versions de Cléa apportent des corrections, parfois de sécurité. Garde ton installation à jour.

## Savoir s'il y a une nouvelle version

- Sur la forge : la page des [releases](https://git.citizenfive.fr/Citizenfive-fr/Clea/releases).
- Depuis ton serveur :

  ```bash
  docker compose exec app ./clea update-check
  ```

  Cléa demande à la forge quelle est la dernière version stable, et compare avec la tienne. Elle n'envoie rien sur ton installation (voir [Connexions sortantes](Connexions-sortantes)). Tant que Cléa n'existe qu'en pré-version, elle répond qu'aucune version stable n'est publiée : regarde alors la page des releases.

## Avant de mettre à jour

1. **Lis les notes de la version**, et celles des versions que tu sautes. Elles présentent les nouveautés et disent si tu dois modifier ton `docker-compose.yml` ou ton `.env`.
2. **Fais une sauvegarde** et copie-la hors du serveur : dans la page **Sauvegardes**, « Sauvegarder maintenant ». C'est ton seul moyen de revenir en arrière (voir plus bas).
3. **Vérifie la nouvelle image** (conseillé) : voir [Vérifier les téléchargements](Vérifier-les-téléchargements).

## Mettre à jour

Dans le dossier de ton installation :

1. Dans `docker-compose.yml`, à la ligne `image:` du service `app`, remplace l'ancienne version par la nouvelle.
2. Applique les changements demandés par les notes de version, s'il y en a.
3. Télécharge la nouvelle image et relance Cléa :

   ```bash
   docker compose pull
   docker compose up -d
   ```

Au démarrage, Cléa met sa base de données à jour toute seule. Vérifie ensuite qu'elle répond avec la bonne version :

```bash
curl http://127.0.0.1:8080/api/health
```

## Revenir en arrière

Remettre l'ancienne version dans `docker-compose.yml` **ne suffit pas** si la nouvelle a modifié la base de données : l'ancienne version ne reconnaît pas ces changements et refuse de démarrer.

Pour revenir en arrière, il faut l'ancienne version **et** la sauvegarde faite juste avant la mise à jour, restaurée dans une base vide : voir [Sauvegardes](Sauvegardes). Tout ce qui a été saisi entre la sauvegarde et le retour en arrière est perdu.

## PostgreSQL

Le `docker-compose.yml` fixe la version majeure de PostgreSQL (`postgres:18-alpine`). Les mises à jour de PostgreSQL 18 arrivent avec `docker compose pull`, sans rien à faire.

**Ne change pas le numéro de version majeure** (par exemple `18` en `19`) : les données d'une version majeure ne sont pas lisibles par la suivante, et la base ne démarrerait plus. Passer à une nouvelle version majeure demande une procédure à part, qui sera expliquée ici quand Cléa la conseillera.

## Désinstaller

Pour arrêter Cléa en gardant toutes les données (tu pourras la relancer avec `docker compose up -d`) :

```bash
docker compose down
```

Pour tout supprimer, y compris la base de données **et les sauvegardes du serveur** :

```bash
docker compose down -v
```

Cette dernière commande est **définitive**.