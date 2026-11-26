# Documentation de Cléa

Ce wiki explique comment installer Cléa, la faire tourner et protéger les données qu'elle contient. Pour découvrir le projet (ce qu'il est, pourquoi il existe), commence par le [README](https://git.citizenfive.fr/Citizenfive-fr/Clea).

## Sommaire

### Installer et faire tourner Cléa
Pour la personne qui installe et gère Cléa sur un serveur.

- [Installation](Installation) : serveur, Docker, HTTPS, premier lancement
- [Configuration](Configuration) : toutes les variables, leur rôle et leur valeur par défaut
- [Mettre à jour](Mettre-à-jour) : versions, notes de release, PostgreSQL, désinstaller

### Protéger les données
- [Chiffrement](Chiffrement) : ce qui est chiffré, les trois clés, que faire si tu en perds une
- [Sauvegardes](Sauvegardes) : activer, copier ailleurs, vérifier, restaurer

### Administrer
- [Console d'administration](Console-d-administration) : `clea console` et les commandes pour gérer Cléa sur le serveur

### Utiliser Cléa
- [App de bureau](App-de-bureau) : installer, changer de serveur, raccourcis

### Confiance et transparence
- [Vérifier les téléchargements](Vérifier-les-téléchargements) : signatures de l'image et de l'app
- [Connexions sortantes](Connexions-sortantes) : tout ce qui sort, et quand
- Protection des données (à venir) : qui est responsable de quoi, et tout ce qui touche au RGPD pour le projet lui-même

### Participer
- [Signaler un problème](Signaler-un-problème) : bug, erreur juridique ou question

## Un projet indépendant

Je suis DPO de métier, ce qui a motivé la création de cet outil. Ce projet est indépendant de mon activité de DPO : il est utilisable entièrement sans recourir à mes services. L'outil t'accompagne dans ta conformité, mais il ne la garantit pas, ne la fait pas à ta place et ne remplace pas l'avis d'un professionnel ; chaque organisation reste responsable de ses traitements (conformément au RGPD).

Ce qui encadre l'utilisation de Cléa, c'est sa licence : l'[AGPL-3.0](https://git.citizenfive.fr/Citizenfive-fr/Clea/src/branch/main/LICENSE).
