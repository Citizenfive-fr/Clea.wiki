# Chiffrement

Cléa chiffre le contenu sensible de ta base de données. Si quelqu'un récupère une copie de la base (vol du serveur, fuite d'une sauvegarde mal rangée), ce contenu reste illisible sans tes clés.

## Ce qui est chiffré aujourd'hui

Cléa est en pré-version : ce tableau peut encore évoluer, avec de nouvelles données au fil des modules ou des changements de protection. Les notes de chaque version le signalent.

**La règle : tout ce qui peut être chiffré l'est.** Une donnée reste en clair seulement quand la chiffrer rendrait Cléa inutilisable (le serveur doit pouvoir la lire sans clé, ou la comparer directement dans la base) ou n'aurait pas de sens (une clé publique est faite pour être connue). Une colonne dont Cléa n'a pas besoin n'est pas gardée.

Voici toutes les colonnes de la base. Ce qui est **chiffré** l'est avec la clé de l'organisation.

| Table | Colonne | Contenu | Protection | Pourquoi en clair |
|---|---|---|---|---|
| `organizations` | `id` | identifiant de l'organisation | en clair | relie l'organisation à ses comptes et à ses données |
| `organizations` | `name` | nom de l'organisation | **chiffré** |  |
| `organizations` | `require_2fa` | double authentification obligatoire | **chiffré** |  |
| `organizations` | `session_hours`, `invitation_hours` | durées choisies dans Administration | **chiffré** |  |
| `organizations` | `locked_key` | clé de l'organisation | **enfermée** | par la clé maîtresse |
| `organizations` | `recovery_locked_key` | clé de l'organisation | **enfermée** | par la clé de secours |
| `organizations` | `recovery_public_key` | partie publique de la clé de secours | en clair | une clé publique est faite pour être connue : elle permet d'enfermer, pas d'ouvrir |
| `organizations` | `recovery_created_at`, `recovery_source`, `recovery_notice_pending` | date, origine et avertissement de la clé de secours | **chiffré** |  |
| `organizations` | `audit_retention_months` | durée de conservation du journal d'audit | **chiffré** |  |
| `organizations` | `audit_chain_anchor` | numéro et empreinte de la dernière entrée du journal supprimée par la purge | en clair | point de départ de la chaîne du journal ; ne contient ni action ni date |
| `users` | `id`, `organization_id` | identifiants | en clair | relient le compte à son organisation |
| `users` | `email` | adresse email | **chiffré** |  |
| `users` | `email_hash` | empreinte de l'email | **empreinte** | sert à la connexion et à éviter les doublons |
| `users` | `username` | nom d'utilisateur | **chiffré** |  |
| `users` | `username_hash` | empreinte du nom | **empreinte** | sert à éviter les doublons |
| `users` | `role` | propriétaire, admin ou membre | **chiffré** |  |
| `users` | `password_hash` | mot de passe | **empreinte** | Argon2id : on ne peut pas retrouver le mot de passe |
| `users` | `totp_secret` | secret de la double authentification | **chiffré** |  |
| `users` | `totp_enabled` | double authentification activée | **chiffré** |  |
| `users` | `totp_last_step` | dernier code de double authentification utilisé (un compteur, pas le code) | en clair | empêche de réutiliser un code : la base le compare directement, sans clé |
| `users` | `created_at` | date de création | **chiffré** |  |
| `invitations` | `id`, `organization_id`, `invited_by` | identifiants | en clair | relient l'invitation à l'organisation et à la personne qui invite |
| `invitations` | `email`, `username`, `role` | personne invitée | **chiffré** |  |
| `invitations` | `email_hash` | empreinte de l'email | **empreinte** | sert à éviter les doublons |
| `invitations` | `token_hash` | lien d'invitation | **empreinte** | seule une empreinte du lien est gardée |
| `invitations` | `expires_at` | date d'expiration | en clair | Cléa supprime les invitations expirées directement dans la base |
| `sessions` | `id`, `user_id` | identifiants | en clair | relient la session à son compte |
| `sessions` | `token_hash` | jeton de connexion | **empreinte** | seule une empreinte du jeton est gardée |
| `sessions` | `expires_at` | date d'expiration | en clair | Cléa vérifie et supprime les sessions expirées directement dans la base |
| `news_favorites` | `id`, `organization_id`, `added_by` | identifiants | en clair | relient le favori à l'organisation et à la personne qui l'a gardé |
| `news_favorites` | `link`, `title`, `source` | article gardé dans Actualités | **chiffré** |  |
| `news_favorites` | `link_hash` | empreinte du lien | **empreinte** | sert à éviter les doublons |
| `news_favorites` | `created_at` | date | **chiffré** |  |
| `audit_logs` | `id`, `organization_id`, `user_id`, `resource_id` | identifiants | en clair | relient l'action à l'organisation, à la personne et à ce qui a été touché |
| `audit_logs` | `action`, `resource_type` | type d'action sensible (connexion, échec de connexion, invitation, suppression de compte, changement de clé…) | **chiffré** |  |
| `audit_logs` | `created_at` | date | **chiffré** |  |
| `audit_logs` | `seq` | numéro de l'entrée | en clair | sert à ranger le journal et à repérer une entrée manquante ; le nombre d'entrées se compte de toute façon |
| `audit_logs` | `chain` | empreinte de l'entrée, liée à la précédente | **empreinte** | repère une entrée supprimée, déplacée ou modifiée |
| `backup_settings` | `id`, `organization_id` | identifiants | en clair | relient les réglages à l'organisation |
| `backup_settings` | `public_key` | partie publique de la clé de sauvegarde | en clair | une clé publique est faite pour être connue : elle permet d'enfermer, pas d'ouvrir |
| `backup_settings` | `frequency`, `month_day`, `week_day`, `retention_days` | réglages des sauvegardes | **chiffré** |  |
| `backup_settings` | `key_created_at`, `last_backup_at` | dates de la clé et de la dernière sauvegarde | **chiffré** |  |
| `setup_state` | `id`, `completed` | installation faite ou non | en clair | Cléa doit le savoir avant qu'aucune clé n'existe |

### Les empreintes

Pour te connecter, Cléa doit retrouver ton compte à partir de ton email, sans le garder en clair. Elle enregistre donc, à côté de l'email chiffré, une **empreinte** : une valeur calculée à partir de l'email et d'une clé tirée de la clé de l'organisation. Avec un email qu'on connaît déjà, on peut retrouver le compte ; avec l'empreinte seule, on ne peut pas retrouver l'email. Même principe pour les noms d'utilisateur et les liens des favoris. Cette empreinte est un HMAC-SHA256.

## Les trois clés

| Clé | Où elle se trouve | À quoi elle sert |
|---|---|---|
| **Clé de l'organisation** | dans la base, enfermée | chiffre et déchiffre le contenu. Chaque organisation a la sienne, tirée au hasard. Tu ne la vois jamais. |
| **Clé maîtresse** | dans le `.env` du serveur (`APP_SECRET_KEY` ou `APP_KEY_FILE`), jamais dans la base | enferme la clé de l'organisation. C'est toi qui la choisis à l'installation. |
| **Clé de secours** | chez toi, imprimée | un double : elle enferme aussi la clé de l'organisation. Elle sert si la clé maîtresse est perdue. Affichée une seule fois, à l'installation ; Cléa n'en garde que la partie publique. |

Au démarrage, Cléa ouvre la clé de chaque organisation avec la clé maîtresse. Si elle n'y arrive pas (mauvaise clé, clé changée à la main), elle refuse de démarrer plutôt que de tourner sans pouvoir lire les données.

Comment chaque clé fait son travail :

- **Clé de l'organisation** : chiffre le contenu avec AES-256-GCM.
- **Clé maîtresse** : enferme la clé de l'organisation avec AES-256-GCM.
- **Clé de secours** : enferme la clé de l'organisation avec HPKE (ML-KEM-1024 + P-384, HKDF-SHA384, AES-256-GCM).

Chaque valeur chiffrée est liée à sa ligne, à son champ et à son organisation : copiée ailleurs dans la base, elle ne s'ouvre plus.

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
