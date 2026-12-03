# CLAUDE.md

Ce dépôt contient des Dockerfiles PHP (Alpine) enrichis d'extensions et d'outils, publiés sur Docker Hub sous `ihneo/php`.

## Structure

```
<version>/alpine/<cli|fpm>/Dockerfile
```

- Versions maintenues : `7.4`, `8.4`, `8.5`, `8.6`.
- Chaque version a deux variantes : `cli` (basée sur `php:<version>-cli-alpine`) et `fpm` (basée sur `php:<version>-fpm-alpine`).
- Pour une même version, les Dockerfiles `cli` et `fpm` sont identiques à l'exception de la ligne `FROM`.
- Contenu des images 8.x : bash, gmp, mysqli/pdo/pdo_mysql, zip, exif, intl, gd, bcmath, git, Composer 2.
- À partir de 8.6, les images officielles `php:<version>-{cli,fpm}-alpine` sont en ZTS (8.5 et avant : NTS). Il n'existe pas de variante fpm NTS : on garde les images par défaut (ZTS) pour cli et fpm, ces images n'étant pas destinées à la prod.
- Imagick est désactivé (commenté) en 8.x à cause de https://github.com/Imagick/imagick/issues/640.
- L'image 7.4 est un cas particulier : elle inclut imagick et deux binaires Composer (`composer` en v1, `composer2` en v2). Ne pas l'aligner sur les 8.x sans demande explicite.
- PHP 7.4 n'est plus supporté officiellement et ses builds échouent : elle n'est volontairement pas proposée dans le workflow, on conserve les images déjà publiées sur Docker Hub.

## Publication (`.github/workflows/dockerhub.yml`)

- Workflow `workflow_dispatch` manuel : on choisit la version PHP (`phpver`) dans une liste d'options.
- Une matrice construit `cli` et `fpm` pour `linux/amd64` et `linux/arm64`, puis pousse le tag `<version>-<cli|fpm>-alpine`.
- Le tag `latest` est ajouté uniquement au job `cli-alpine` quand `phpver` vaut `tag_latest_on`.

## Ajouter une nouvelle version PHP

1. Vérifier que les images de base `php:<version>-cli-alpine` et `php:<version>-fpm-alpine` existent sur Docker Hub.
2. Copier le dossier de la dernière version (`<version>/alpine/{cli,fpm}/Dockerfile`) et ne changer que la ligne `FROM`.
3. Ajouter la version dans les `options` du workflow (en tête de liste) et retirer celles qui ne sont plus maintenues.
4. Mettre à jour `tag_latest_on` si la nouvelle version devient `latest`.
5. Mettre à jour la liste « Supported tags » du `README.md` (tags cli puis fpm, `latest` sur la version cli de `tag_latest_on`).

## Conventions

- Messages de commit au format Conventional Commits (`feat(php): add 8.5`, `fix(bcmath): ...`, `feat(gha): update actions`).
- Les dépendances sont suivies par Renovate (`renovate.json`).
- Tester localement une image : `docker build -t test <version>/alpine/<cli|fpm>`.
