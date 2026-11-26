# Connexions sortantes

Cléa n'envoie aucune télémétrie (pas de statistiques d'usage, pas de rapport d'erreur automatique) et ne passe par aucun prestataire tiers. Voici la liste complète de ce qui sort du serveur et de l'app de bureau, et quand.

## Du serveur Cléa

| Quand | Vers | Ce qui est envoyé |
|---|---|---|
| Quelqu'un ouvre la page **Actualités** | `www.cnil.fr` et `www.edpb.europa.eu` (leurs flux d'actualités) | une demande de lecture du flux, avec l'identifiant neutre `Mozilla/5.0` : le site ne sait pas que c'est Cléa. Rien sur ton organisation ni sur la personne qui consulte la page. |
| La personne qui installe et gère Cléa lance `clea update-check` | `git.citizenfive.fr` (la forge du projet) | une demande de la dernière version stable. Ni ta version (la comparaison se fait chez toi), ni identifiant de logiciel, ni cookie. |

Pour les Actualités, Cléa garde les flux 10 minutes en mémoire : plusieurs personnes qui ouvrent la page dans ce délai ne déclenchent qu'une seule demande. Rien n'est enregistré dans la base, à part les favoris que ton équipe choisit.

Dans les deux cas, le site contacté voit l'adresse IP de ton serveur, comme pour toute connexion à Internet.

Tout le reste (polices, icônes, styles, scripts) est servi par Cléa elle-même : les pages ne chargent rien depuis un autre site, et le navigateur des personnes qui utilisent Cléa ne contacte que ton serveur.

## De l'app de bureau

| Quand | Vers | Ce qui est envoyé |
|---|---|---|
| Tu valides une adresse de serveur (premier lancement, changement de serveur) | ce serveur, `/api/health` | une demande pour vérifier que c'est bien un Cléa. Ni nom, ni version de l'app. |
| À l'utilisation | ton Cléa, et lui seul | les pages de Cléa, comme dans un navigateur |

Les autres liens (sources des Actualités, wiki…) s'ouvrent dans ton navigateur habituel, pas dans l'app.

## Ce qui ne sort jamais

- Le contenu de ton organisation et les données des personnes qui utilisent Cléa.
- Les clés (maîtresse, de secours, de sauvegarde).
- Les sauvegardes : elles restent dans le dossier du serveur, c'est toi qui les copies ailleurs.
