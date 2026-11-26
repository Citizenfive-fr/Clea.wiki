# Chiffrement

Cléa chiffre le contenu sensible de ta base de données. Si quelqu'un récupère une copie de la base (vol du serveur, fuite d'une sauvegarde mal rangée), ce contenu reste illisible sans tes clés.

## Ce qui est chiffré aujourd'hui

Cléa est en pré-version : ce tableau peut encore évoluer, avec de nouvelles données au fil des modules ou des changements de protection. Les notes de chaque version le signalent.

| Donnée | Protection | Détail |
|---|---|---|
| Contenu des modules de conformité (registre, analyses, demandes de droits…), à venir | **chiffré** | règle du projet : chaque module sera chiffré dès sa création, avec la clé de l'organisation |
| Secret de la double authentification | **chiffré** | avec la clé de l'organisation |
| Mots de passe | **empreinte** | jamais enregistrés tels quels : seulement une empreinte Argon2, dont on ne peut pas retrouver le mot de passe |
| Sessions et liens d'invitation | **empreinte** | seulement une empreinte du jeton, pas le jeton lui-même |
| [Sauvegardes](Sauvegardes) | **chiffré** | avec la clé de sauvegarde, que le serveur n'a pas |
| Nom de l'organisation, noms d'utilisateur, adresses email, rôles | en clair | Cléa en a besoin pour la connexion et les invitations |
| Page Comprendre le RGPD | non concerné | contenu fixe, le même pour tout le monde : aucune donnée de ton organisation |
| Favoris de la page Actualités | en clair | liens, titres et sources d'articles publics |
| Journal d'audit | en clair | seulement le type d'action sensible (invitation, suppression de compte, changement de mot de passe, déconnexion, téléchargement d'une sauvegarde…), le compte concerné et la date ; pas d'adresse IP |
| Réglages des sauvegardes, dates (création, modification, expiration) | en clair | nécessaires au fonctionnement |

## Les trois clés

| Clé | Où elle se trouve | À quoi elle sert |
|---|---|---|
| **Clé de l'organisation** | dans la base, enfermée | chiffre et déchiffre le contenu. Chaque organisation a la sienne, tirée au hasard. Tu ne la vois jamais. |
| **Clé maîtresse** | dans le `.env` du serveur (`APP_SECRET_KEY` ou `APP_KEY_FILE`), jamais dans la base | enferme la clé de l'organisation. C'est toi qui la choisis à l'installation. |
| **Clé de secours** | chez toi, imprimée | un double : elle enferme aussi la clé de l'organisation. Elle sert si la clé maîtresse est perdue. Affichée une seule fois, à l'installation ; Cléa n'en garde que la partie publique. |

Au démarrage, Cléa ouvre la clé de chaque organisation avec la clé maîtresse. Si elle n'y arrive pas (mauvaise clé, clé changée à la main), elle refuse de démarrer plutôt que de tourner sans pouvoir lire les données.

Les techniques utilisées : AES-256-GCM pour le contenu, HPKE (X25519, HKDF-SHA256, AES-256-GCM) pour la clé de secours. Chaque valeur chiffrée est liée à sa ligne et à son organisation : copiée ailleurs dans la base, elle ne s'ouvre plus.

## Garder les clés

- **Clé maîtresse** et **clé de secours** : imprime-les et range-les dans un endroit sûr, hors du serveur, **à part l'une de l'autre**. Si elles sont au même endroit, un seul incident (incendie, vol) fait tout perdre, ou tout trouver.
- Ne les mets pas dans un gestionnaire de mots de passe ni dans un document en ligne : ce sont les clés de tout le contenu de ton organisation.
- Tu peux vérifier à tout moment que ta clé de secours est la bonne, sans rien changer : **Mon profil**, section **Clé de secours**, « Vérifier ma clé de secours », avec le compte propriétaire.

## Si tu perds une clé

La section **Clé de secours** de **Mon profil** n'apparaît que pour le compte propriétaire. Les commandes, elles, se lancent sur le serveur : elles ne dépendent d'aucun compte de Cléa, seulement de l'accès au serveur.

| Situation | Ce qui se passe | Que faire |
|---|---|---|
| Clé de secours perdue, clé maîtresse connue | rien de grave pour l'instant | en créer une nouvelle (voir plus bas) |
| Clé maîtresse perdue, clé de secours connue | Cléa ne démarre plus | récupérer avec la clé de secours (voir plus bas) |
| Les deux perdues | **le contenu chiffré est perdu**, pour de bon | rien : personne ne peut l'ouvrir, pas même le projet Cléa |

Les commandes ci-dessous se lancent sur le serveur, dans le dossier de ton installation. Les clés se donnent toujours dans un fichier, jamais tapées dans la commande : elles resteraient sinon dans l'historique du terminal. Avec Docker, le tiret (`-`) suivi de `<` et du fichier passe son contenu à Cléa. Toutes ces commandes sont aussi dans la [Console d'administration](Console-d-administration), expliquées une à une.

### Créer une nouvelle clé de secours

Si tu connais encore ta clé de secours actuelle, le plus simple est de passer par **Mon profil**, section **Clé de secours**, « Remplacer ma clé de secours », avec le compte propriétaire (il faut la clé actuelle et ton mot de passe).

Si elle est perdue, la personne qui installe et gère Cléa la recrée depuis le serveur (Cléa peut rester en marche) :

```bash
docker compose exec app ./clea new-recovery-key
```

La nouvelle clé s'affiche une seule fois : imprime-la. L'ancienne ne marche plus. Sur son compte, le propriétaire voit un avertissement dans Cléa : une nouvelle clé de secours a été créée.

### Récupérer avec la clé de secours (clé maîtresse perdue)

1. Arrête Cléa : `docker compose stop app`
2. Crée une nouvelle clé maîtresse et mets-la à la place de l'ancienne dans le `.env` (`APP_SECRET_KEY`) :

   ```bash
   openssl rand -hex 64
   ```

3. Mets ta clé de secours dans un fichier, par exemple `secours.txt`, puis :

   ```bash
   docker compose run --rm -T app recover - < secours.txt
   ```

   Cléa rouvre la clé de l'organisation avec la clé de secours, l'enferme avec la nouvelle clé maîtresse, puis **affiche une nouvelle clé de secours** : imprime-la, l'ancienne ne marche plus.
4. Supprime le fichier de l'ancienne clé : `shred -u secours.txt`
5. Relance Cléa : `docker compose up -d`

Range la nouvelle clé maîtresse et la nouvelle clé de secours comme expliqué plus haut.

### Changer de clé maîtresse

À faire si tu penses que la clé maîtresse a pu être vue par quelqu'un d'autre, ou quand une personne qui la connaissait quitte l'organisation.

1. Arrête Cléa : `docker compose stop app`
2. Prépare la nouvelle clé dans un fichier :

   ```bash
   openssl rand -hex 64 > nouvelle-cle.txt
   chmod 600 nouvelle-cle.txt
   ```

3. Lance le changement (l'ancienne clé est lue dans le `.env`, la nouvelle dans le fichier) :

   ```bash
   docker compose run --rm -T app rotate-key - < nouvelle-cle.txt
   ```

4. Remplace l'ancienne clé par la nouvelle dans le `.env` (`APP_SECRET_KEY`).
5. Relance Cléa : `docker compose up -d`
6. Imprime la nouvelle clé, range-la, puis supprime le fichier : `shred -u nouvelle-cle.txt`

La clé de secours ne change pas : elle reste valable.

Changer la clé maîtresse ne change pas la clé de l'organisation : le contenu n'est pas rechiffré. Les anciennes sauvegardes restent donc lisibles avec ta clé de sauvegarde, mais elles contiennent la clé de l'organisation enfermée avec **l'ancienne** clé maîtresse : pour restaurer une sauvegarde faite avant le changement, il faudra l'ancienne clé maîtresse, ou la clé de secours qui était valable au moment de cette sauvegarde. Cléa le signale au moment de la restauration.
