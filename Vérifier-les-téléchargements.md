# Vérifier les téléchargements

L'image Docker et l'app de bureau sont **signées** par le projet. Vérifier la signature prouve que ce que tu télécharges vient bien du projet et n'a pas été modifié en route, même si le serveur de téléchargement était compromis. C'est facultatif, mais conseillé pour un outil qui garde des données de conformité.

## Ce qu'il te faut

- **cosign**, version 3 ou plus récente : souvent dans les paquets de ta distribution, sinon sur les [releases de cosign](https://github.com/sigstore/cosign/releases).
- **La clé publique du projet**, `cosign.pub` :

  ```bash
  curl -fsSLO https://raw.githubusercontent.com/Citizenfive-fr/Clea/main/cosign.pub
  ```

  Pour une version jusqu'à 0.3.7, publiée avant le passage sur GitHub, prends `cosign-forge.pub` à la place, et remplace `cosign.pub` par `cosign-forge.pub` dans les commandes plus bas :

  ```bash
  curl -fsSLO https://raw.githubusercontent.com/Citizenfive-fr/Clea/main/cosign-forge.pub
  ```

- **OpenSSL**, version 3.5 ou plus récente.
- **La clé publique du projet**, `slh-dsa.pub` :

  ```bash
  curl -fsSLO https://raw.githubusercontent.com/Citizenfive-fr/Clea/main/slh-dsa.pub
  ```

- `sha512sum`, pour l'app de bureau.

## L'image Docker

Remplace `X.Y.Z` par la version que tu installes :

```bash
cosign verify --key cosign.pub ghcr.io/citizenfive-fr/clea:X.Y.Z
```

Si tout va bien, cosign affiche :

```
Verification for ghcr.io/citizenfive-fr/clea:X.Y.Z --
The following checks were performed on each of these signatures:
  - The cosign claims were validated
  - Existence of the claims in the transparency log was verified offline
  - The signatures were verified against the specified public key
```

Si l'image n'est pas signée par le projet, cosign affiche une erreur (`no matching signatures`).

Sur la [page du paquet](https://github.com/Citizenfive-fr/Clea/pkgs/container/clea), les étiquettes qui commencent par `sha256-` et finissent par `.sig` sont ces signatures, pas des versions à installer.

## L'app de bureau

Dans la [release](https://github.com/Citizenfive-fr/Clea/releases), télécharge, en plus du fichier de l'app (`.deb` ou `.AppImage`) :

- `SHA512SUMS` : la liste des empreintes des fichiers de l'app ;
- `SHA512SUMS.sigstore.json` : la signature de cette liste par cosign ;
- `SHA512SUMS.slhdsa` : sa signature avec OpenSSL.

Mets tout dans le même dossier, avec `cosign.pub`, puis :

```bash
cosign verify-blob --key cosign.pub --bundle SHA512SUMS.sigstore.json SHA512SUMS
sha512sum -c --ignore-missing SHA512SUMS
```

- La première commande prouve que la liste des empreintes vient du projet. Réponse attendue : `Verified OK`.
- La seconde vérifie que ton fichier correspond à la liste. Réponse attendue, par exemple : `clea_X.Y.Z_amd64.deb: OK`.

Les deux doivent réussir.

Pour vérifier aussi la signature avec OpenSSL, avec `slh-dsa.pub` dans le même dossier :

```bash
openssl pkeyutl -verify -rawin -pubin -inkey slh-dsa.pub -in SHA512SUMS -sigfile SHA512SUMS.slhdsa
```

Réponse attendue : `Signature Verified Successfully`.

## Si la vérification échoue

N'installe pas le fichier. Retélécharge-le depuis GitHub, et vérifie que `cosign.pub` vient bien de l'adresse ci-dessus, et que tu utilises la bonne clé pour la version. Si l'échec continue, c'est peut-être une tentative de fausse version : préviens le projet sans l'annoncer publiquement, comme expliqué dans [SECURITY.md](https://github.com/Citizenfive-fr/Clea/blob/main/SECURITY.md).
