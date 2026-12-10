# Console d'administration

Les tâches de gestion de Cléa qui touchent au serveur (sauvegardes, clés, mises à jour) ne se font pas depuis l'app web : elles se lancent sur le serveur. La **console** les regroupe dans un menu, chacune expliquée, avec une confirmation avant toute action risquée. Les mêmes tâches existent aussi en commandes directes.

## Ouvrir la console

Dans le dossier de ton installation, Cléa en marche :

```bash
docker compose exec app ./clea console
```

Pour en sortir : `q`, ou `Ctrl+D`.

Quand Cléa est arrêtée (`docker compose stop app`), ouvre la console avec `docker compose run --rm -it app console`.

En haut, la console affiche l'état : Cléa **en marche** ou **arrêtée**, et les sauvegardes configurées ou non. Les actions qui demandent que Cléa soit arrêtée sont marquées « (arrête Cléa d'abord) » tant qu'elle tourne, et la console les refuse.

## Le menu

| Choix | Action | Cléa doit être arrêtée | Confirmation |
|---|---|---|---|
| 1 | Faire une sauvegarde maintenant | non | non |
| 2 | Vérifier les empreintes des sauvegardes | non | non |
| 3 | Restaurer une sauvegarde | **oui** | taper `RESTAURER` |
| 4 | Changer la clé maîtresse | **oui** | taper `oui` |
| 5 | Clé maîtresse perdue : récupérer avec la clé de secours | **oui** | taper `oui` |
| 6 | Créer une nouvelle clé de secours | non | taper `oui` |
| 7 | Vérifier les mises à jour | non | non |
| 8 | Lire le journal d'audit | non | non |
| a | Aide : toutes les commandes | | |
| q | Quitter | | |

Ce que fait chaque action, et quand l'utiliser : [Sauvegardes](Sauvegardes) pour 1 à 3, [Chiffrement](Chiffrement) pour 4 à 6, [Mettre à jour](Mettre-à-jour) pour 7, et [Journal d'audit](#journal-d-audit) plus bas pour 8.

## Les clés : toujours dans un fichier

Quand une action a besoin d'une clé, la console demande le **chemin d'un fichier** qui la contient, jamais la clé elle-même : une clé tapée resterait affichée à l'écran. Si tu colles une clé à la place d'un chemin, la console refuse.

Avec Docker, la console tourne **dans le conteneur**, qui ne voit pas les fichiers de ton serveur. Pour les actions 3, 4 et 5, le plus simple est donc d'utiliser les commandes directes ci-dessous, qui lisent la clé depuis ton serveur sans la copier dans le conteneur. Les pages [Sauvegardes](Sauvegardes) et [Chiffrement](Chiffrement) donnent les étapes complètes.

## Les commandes directes

Chaque action du menu existe en commande. Avec Docker :

| Commande | Action | Cléa doit être arrêtée |
|---|---|---|
| `docker compose exec app ./clea backup` | faire une sauvegarde | non |
| `docker compose exec app ./clea backup-verify` | vérifier les empreintes des sauvegardes | non |
| `docker compose run --rm -T -v "$PWD/restauration:/restauration:ro" app restore /restauration/<fichier>.backup - < cle-sauvegarde.txt` | restaurer (voir [Sauvegardes](Sauvegardes)) | **oui** |
| `docker compose run --rm -T app rotate-key - < nouvelle-cle.txt` | changer la clé maîtresse | **oui** |
| `docker compose run --rm -T app recover - < secours.txt` | récupérer avec la clé de secours | **oui** |
| `docker compose exec app ./clea new-recovery-key` | créer une nouvelle clé de secours | non |
| `docker compose exec app ./clea update-check` | vérifier les mises à jour (désactivé pour l'instant) | non |
| `docker compose exec app ./clea audit` | lire le journal d'audit | non |
| `docker compose exec app ./clea help` | afficher l'aide | non |

Deux façons de lancer :

- **`docker compose exec`** : dans le conteneur de Cléa déjà en marche. Pour les actions qui marchent pendant que Cléa tourne.
- **`docker compose run --rm`** : dans un conteneur temporaire, supprimé à la fin. Pour les actions qui demandent que Cléa soit arrêtée (`docker compose stop app` d'abord).

Le tiret (`-`) suivi de `<` et d'un fichier : ton terminal lit le fichier sur ton serveur et passe son contenu à Cléa. La clé ne s'affiche pas et ne reste pas dans l'historique du terminal.

## Journal d'audit

Cléa note les actions sensibles : connexions et échecs de connexion, comptes créés ou supprimés, double authentification activée ou désactivée, clés et réglages modifiés. Le contenu des modules n'y figure jamais, ni aucune adresse IP. Lors d'un échec de connexion, rien de ce qui a été tapé n'est noté.

Ce journal est chiffré dans la base, comme le reste des données. Il est aussi **chaîné** : chaque entrée porte un numéro et une empreinte liée à l'entrée précédente. Une entrée supprimée, déplacée ou modifiée dans la base casse la chaîne, et Cléa le signale.

Les entrées plus anciennes que la durée de conservation (6 mois par défaut, de 1 à 36 mois, réglable dans la page **Administration**) sont supprimées automatiquement.

Pour le lire depuis le serveur, utilise le choix 8 de la console ou `clea audit`. La commande le déchiffre avec la clé maîtresse et affiche :
- l'état de la chaîne : intacte, ou le numéro de l'entrée où elle casse ;
- les 50 dernières actions, de la plus récente à la plus ancienne, avec leur numéro, la date (UTC) et la personne qui a agi ;
- l'empreinte de la dernière entrée. Note-la de temps en temps hors du serveur : si elle ne se retrouve plus un jour dans le journal, des entrées récentes ont été supprimées.

Dans Cléa, le compte propriétaire lit le même journal dans la page **Journal d'audit**, avec des filtres par date, heure, personne et empreinte. Si la chaîne est cassée, il peut constater la rupture, avec son mot de passe : le constat est noté dans le journal, et une nouvelle rupture après lui redéclenche l'alerte.
