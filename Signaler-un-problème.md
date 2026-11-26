# Signaler un problème

Les retours se font dans les [issues de la forge](https://git.citizenfive.fr/Citizenfive-fr/Clea/issues) du projet (il faut un compte sur la forge). Le dépôt GitHub n'est qu'une copie : ses issues sont fermées.

## Une faille de sécurité ?

**N'ouvre pas d'issue** : elle serait visible par tout le monde avant d'être corrigée. Écris directement au projet, comme expliqué dans [SECURITY.md](https://git.citizenfive.fr/Citizenfive-fr/Clea/src/branch/main/SECURITY.md).

## Choisir le bon modèle

Quand tu crées une issue, la forge te propose trois modèles :

| Modèle | Pour |
|---|---|
| **Problème ou suggestion technique** | un bug, un écran cassé, une lenteur, une amélioration technique. Décris le problème, ce que tu attendais, et les étapes pour le reproduire. |
| **Erreur ou suggestion juridique** | une erreur, une imprécision ou un manque dans le contenu juridique (RGPD, droits, obligations). Indique le texte concerné, ce qui ne va pas, et ta source (texte officiel, décision de la CNIL…). |
| **Autre** | une question, une idée, ou ce qui ne rentre dans aucune des deux catégories. |

Avant d'en ouvrir une, regarde si une issue proche n'existe pas déjà.

## Ce qui aide à corriger un bug

- **Ta version de Cléa** : `curl http://127.0.0.1:8080/api/health` sur le serveur, ou en haut de la [Console d'administration](Console-d-administration).
- **Comment Cléa est installée** : avec le `docker-compose.yml` du wiki, ou autrement.
- **Les messages d'erreur**, s'il y en a : `docker compose logs app` sur le serveur.

## Pas de données réelles

Une issue est publique. **N'y colle jamais de données réelles** : ni données personnelles (noms, adresses email, adresses IP), ni contenu de ta conformité, ni clé, ni extrait du `.env`. Remplace-les par des exemples (`personne@exemple.fr`, `192.0.2.1`…), et relis les journaux avant de les copier : ils contiennent parfois des adresses ou des noms.

Si tu as collé une donnée réelle par erreur, modifier l'issue ne suffit pas : la forge garde l'historique des modifications. Préviens le projet pour qu'elle soit supprimée.
