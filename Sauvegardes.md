# Sauvegardes

Cléa sauvegarde toute sa base de données dans des fichiers chiffrés. Le serveur peut les créer, mais pas les relire : seule ta **clé de sauvegarde**, gardée hors du serveur, permet de les restaurer. Une sauvegarde volée sur le serveur ne révèle donc rien. Les fichiers sont chiffrés avec HPKE (ML-KEM-1024 + P-384, HKDF-SHA384, AES-256-GCM).

## Ce qu'il faut savoir avant

- Une sauvegarde contient toute la base : organisation, comptes, contenu chiffré, réglages. Les sessions ne sont pas sauvegardées : après une restauration, tout le monde se reconnecte.
- **Une sauvegarde sur le même serveur ne protège pas d'une panne de ce serveur.** Copie-les ailleurs (voir plus bas).
- Une sauvegarde se restaure avec **la version de Cléa qui l'a faite**. Pour restaurer une sauvegarde ancienne, installe cette version, restaure, puis mets à jour.
- Le contenu chiffré d'une sauvegarde s'ouvre avec ta clé maîtresse ou ta clé de secours, comme la base elle-même (voir [Chiffrement](Chiffrement)). Garde-les aussi.

## Qui peut faire quoi

| Action | Propriétaire | Administrateur | Membre |
|---|---|---|---|
| Activer les sauvegardes, choisir la fréquence et la conservation | oui | non | non |
| Voir l'état et la liste des sauvegardes | oui | oui | non |
| Lancer une sauvegarde tout de suite | oui | oui | non |
| Télécharger une sauvegarde | oui | non | non |
| Vérifier ou remplacer la clé de sauvegarde | oui | non | non |
| Restaurer | non | non | non |

La restauration ne se fait pas depuis l'app : seulement sur le serveur, par la personne qui installe et gère Cléa (voir plus bas).

## Activer les sauvegardes

1. Côté serveur, la variable `BACKUP_DIR` doit indiquer un dossier. C'est déjà le cas avec le `docker-compose.yml` de la page [Installation](Installation) (`/app/backups`, dans le volume `backups`). Sans elle, la page **Sauvegardes** indique que les sauvegardes ne sont pas configurées.
2. Avec le compte propriétaire, ouvre la page **Sauvegardes** et clique sur **Activer les sauvegardes** (ton mot de passe est demandé).
3. Cléa affiche ta **clé de sauvegarde** (`CLEA-BACKUP-KEY-V2-…`), une seule fois. Imprime-la et range-la hors du serveur, comme tes autres clés. Sans elle, aucune sauvegarde ne peut être restaurée.

## Fréquence et conservation

Dans la page **Sauvegardes**, le propriétaire choisit :

- **Sauvegarde automatique** : chaque jour, chaque semaine (le jour de ton choix), chaque mois (un jour entre le 1er et le 28, pour que la date existe chaque mois), ou jamais (seulement à la main).
- **Conservation** : le nombre de jours pendant lesquels une sauvegarde reste sur le serveur (30 par défaut, de 1 à 3650). Passé ce délai, elle est supprimée avec son empreinte.

Cléa vérifie toutes les 15 minutes si une sauvegarde est due. Les sauvegardes hebdomadaires et mensuelles partent à partir de minuit (heure UTC) du jour choisi.

Le bouton **Sauvegarder maintenant** fait une sauvegarde tout de suite, quelle que soit la fréquence. Pense à l'utiliser avant une mise à jour.

## Les fichiers

Chaque sauvegarde fait deux fichiers dans `BACKUP_DIR` :

- `clea-<date>-<identifiant>.backup` : la sauvegarde chiffrée ;
- `clea-<date>-<identifiant>.backup.sha512` : son **empreinte**, qui permet de vérifier que le fichier n'a pas été abîmé ou modifié.

Garde toujours les deux ensemble.

## Copier les sauvegardes hors du serveur

Deux façons :

- **Depuis la page Sauvegardes** (compte propriétaire) : bouton de téléchargement à côté de chaque sauvegarde et de son empreinte.
- **Depuis le serveur**, pour tout copier d'un coup :

  ```bash
  docker compose cp app:/app/backups ./copie-sauvegardes
  ```

  Puis envoie ce dossier sur un autre disque ou un autre serveur, avec l'outil de ton choix.

Fais-le régulièrement, et automatise-le si tu peux : une sauvegarde qui n'existe que sur le serveur disparaît avec lui.

## Vérifier

- **Une copie** : dans le dossier qui contient les fichiers `.backup` et `.sha512`, cette commande vérifie que chaque copie est intacte, sans Cléa et sans la clé :

  ```bash
  sha512sum -c *.sha512
  ```

- **Sur le serveur** : `docker compose exec app ./clea backup-verify` vérifie toutes les sauvegardes du dossier.
- **Ta clé** : dans la page **Sauvegardes**, « Vérifier ma clé de sauvegarde » (compte propriétaire). Rien n'est modifié : c'est pour savoir avant d'en avoir besoin si ta clé est la bonne.
- **La restauration** : une sauvegarde n'est utile que si elle se restaure. De temps en temps (par exemple tous les six mois, et après un changement de clé), restaure une copie sur une installation de test, en suivant la procédure plus bas : c'est la seule façon de savoir que tout fonctionnera le jour où tu en auras besoin.

## Remplacer la clé de sauvegarde

Si ta clé a pu être vue par quelqu'un d'autre ou si tu l'as perdue : page **Sauvegardes**, « Créer une nouvelle clé » (compte propriétaire, avec ton mot de passe). Les prochaines sauvegardes utilisent la nouvelle clé. **Les sauvegardes déjà faites restent liées à l'ancienne** : garde l'ancienne clé tant qu'elles existent, ou fais une nouvelle sauvegarde tout de suite.

## Restaurer

La restauration remplace toute la base. Elle ne se fait pas depuis l'app, pour que ta clé de sauvegarde ne passe jamais par le serveur web. Elle se fait sur le serveur, **dans une base vide**, par la personne qui installe et gère Cléa.

1. **Prépare une installation neuve** en suivant [Installation](Installation), avec :
   - la **version de Cléa qui a fait la sauvegarde** (à la ligne `image:`) ;
   - dans le `.env`, la **clé maîtresse** de l'époque. Si elle est perdue, mets une nouvelle clé : tu utiliseras la clé de secours à l'étape 6.

   **Ne fais pas** l'étape « Premier lancement » : la base doit rester vide.
2. Démarre seulement la base de données :

   ```bash
   docker compose up -d db
   ```

3. Dans le dossier de l'installation, crée un dossier `restauration` et mets-y la sauvegarde **et** son empreinte. Rends-les lisibles par Cléa (elles sont chiffrées, ce n'est pas un risque) :

   ```bash
   chmod 755 restauration
   chmod 644 restauration/*
   ```

4. Mets ta clé de sauvegarde dans un fichier, par exemple `cle-sauvegarde.txt`, puis lance la restauration (remplace le nom du fichier) :

   ```bash
   docker compose run --rm -T -v "$PWD/restauration:/restauration:ro" \
     app restore /restauration/clea-<date>-<identifiant>.backup - < cle-sauvegarde.txt
   ```

   Cléa vérifie l'empreinte, déchiffre et remplit la base. Si le fichier a été modifié, elle refuse.
5. Supprime le fichier de la clé : `shred -u cle-sauvegarde.txt`
6. Si Cléa signale que la clé maîtresse actuelle n'ouvre pas les données, lance la récupération avec la clé de secours qui était valable au moment de la sauvegarde : voir [Chiffrement](Chiffrement).
7. Démarre Cléa : `docker compose up -d`. Tout le monde se reconnecte.
8. Si la sauvegarde venait d'une ancienne version, mets à jour : [Mettre à jour](Mettre-à-jour).
