# App de bureau

L'app de bureau ouvre ton Cléa dans sa propre fenêtre, comme un logiciel installé sur ton ordinateur. Cléa reste sur le serveur : l'app ne fait que s'y connecter, elle ne stocke aucune donnée de ton organisation.

Elle est en essai, et pour l'instant seulement pour **Linux**.

## Installer

Chaque [release](https://git.citizenfive.fr/Citizenfive-fr/Clea/releases) propose l'app en deux formats :

| Format | Pour | Mises à jour du moteur web |
|---|---|---|
| `clea_<version>_amd64.deb` | Debian, Ubuntu, Mint | avec le reste du système : **à préférer** quand c'est possible |
| `clea_<version>_amd64.AppImage` | les autres distributions | seulement en installant une nouvelle AppImage : prends toujours la dernière |

L'app affiche les pages avec WebKitGTK, le moteur web du système. Le `.deb` utilise celui de ton système, mis à jour avec tes autres paquets. L'AppImage embarque sa propre copie, qui ne se met à jour qu'avec une nouvelle AppImage : c'est pour ça que le `.deb` est préférable.

Avant d'installer, tu peux vérifier que le fichier vient bien du projet : voir [Vérifier les téléchargements](Vérifier-les-téléchargements).

**Le `.deb` :**

```bash
sudo apt install ./clea_<version>_amd64.deb
```

Cléa apparaît ensuite dans le menu des applications.

**L'AppImage :** rends-la exécutable, puis lance-la (double-clic, ou depuis un terminal) :

```bash
chmod +x clea_<version>_amd64.AppImage
./clea_<version>_amd64.AppImage
```

Si elle ne démarre pas, il manque souvent FUSE sur le système (paquet `libfuse2` ou `fuse2` selon les distributions). Sans l'installer, tu peux aussi la lancer avec `./clea_<version>_amd64.AppImage --appimage-extract-and-run`.

## Premier lancement

L'app demande l'adresse de ton Cléa, celle que te donne la personne qui l'installe et la gère (par exemple `https://clea.monentreprise.fr`).

- Seules les adresses en `https://` sont acceptées, pour que la connexion soit chiffrée. Exception, pour tester : `http://localhost`.
- Avant de l'enregistrer, l'app vérifie qu'un Cléa répond à cette adresse. Si ce n'est pas le cas, elle le dit (serveur introuvable, pas un Cléa, certificat non valide…) et ne garde rien.
- Le certificat HTTPS du serveur est vérifié avec ceux que ton système reconnaît. Un certificat que ton système ne connaît pas est refusé.

Ensuite, l'app s'ouvre directement sur le tableau de bord, à chaque lancement.

## Au quotidien

- **Seul ton Cléa s'ouvre dans la fenêtre.** Les autres liens (sources des Actualités, wiki…) s'ouvrent dans ton navigateur habituel.
- **Téléchargements** (sauvegardes) : l'app te demande où enregistrer le fichier, puis te dit quand c'est fini.
- **Si le serveur ne répond pas**, une page le dit, avec **Réessayer** et **Changer de serveur**.

| Raccourci | Action |
|---|---|
| Ctrl et + / Ctrl et - | zoomer / dézoomer |
| Ctrl et 0 | revenir à 100 % |
| F5 ou Ctrl+R | recharger la page |
| Ctrl+Maj+S | changer de serveur |

## Changer de serveur

Deux façons :

- Le bouton **Changer de serveur**, en haut de la page d'accueil de Cléa. Le logo Cléa, en haut de la barre latérale, y mène. Ce bouton n'apparaît que dans l'app, pas dans un navigateur.
- Le raccourci **Ctrl+Maj+S**, depuis n'importe quelle page.

L'adresse est enregistrée dans `~/.config/fr.citizenfive.clea/serveur.json`. Pour revenir à l'écran du premier lancement, supprime ce fichier.

## Connexions

L'app ne se connecte qu'à ton Cléa. Quand tu valides une adresse, elle appelle `/api/health` sur ce serveur pour vérifier que c'est un Cléa, sans rien envoyer sur elle-même (ni nom, ni version). Voir aussi [Connexions sortantes](Connexions-sortantes).

## Désinstaller

- `.deb` : `sudo apt remove clea`
- AppImage : supprime le fichier.

Dans les deux cas, supprime aussi le dossier `~/.config/fr.citizenfive.clea` pour effacer l'adresse enregistrée.
