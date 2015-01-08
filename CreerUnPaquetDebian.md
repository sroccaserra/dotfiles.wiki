Dépendances :

- `build-essential`
- `dh-make`
- `devscripts`

## Créer la conf de base

L'idée est d'avoir un répertoire `debian/` (qu'on peut versionner avec le code) avec uniquement la conf debian pour la création du paquet.

Générer le répertoire `debian/` :

```shell
$ dh_make --createorig --native --single -p my-project_0.0.1
```

Attention, dans cette arbo minimale, éditer et remplir correctement les fichiers de conf. Les champs du fichier `debian/control` entre autres sont expliqués [ici](http://www.debian.org/doc/debian-policy/ch-controlfields.html).

Ensuite, éditer le fichier `debian/rules` et écrire la règle `install:`. Lors de la génération du paquet, cette règle utilisera `dh_install` pour inclure le ou les contenus à livrer, et définir où ils devront s'installer.

Par exemple, la règle ci-dessous incluera le contenu `../dist/contents` dans le paquet pour l'installer dans `/srv/my-project/contents` :

Indiquer également la dépendance entre les tâches `binary:` et `install:`.

```makefile
install:
    dh_install ../dist/contents srv/my-project/

binary: install
```

Ajouter un fichier `debian/conffiles`, et y lister tous les fichiers installés par le package qui correspondent à des fichiers de conf.

## Générer un paquet

Créer un répertoire temporaire, et y copier tous les contenus nécessaires à la livraison, dont :
- le répertoire `debian/` définit précédemment,
- et un (ou plusieurs) autres répertoires, avec le(s) contenu(s) à livrer, qui seront ciblés par la règle `install:` lors de la création du package.

Ensuite, aller dans ce répertoire temporaire contenant la copie de `debian/`.

Mettre à jour le numéro de version dans les confs debian avec la commande `dch` :

```shell
$ dch -v "X.X.X-1" "Petite description"
```

Lancer la commande de génération du paquet (utilise les fichiers de conf de `debian/` définis plus haut, dont le fichier `debian/rules`) :

```shell
$ dpkg-buildpackage -us -uc -b
```

Note : cette commande génère un paquet non signé "binary-only" (sans paquet "source"). `-us -uc` pour sauter les signatures gpg, et `-b` pour "binary-only".

## Références

- `man dh_make`
- `man deb-control`

Sur le site Debian :

- https://www.debian.org/doc/manuals/debian-faq/ch-pkg_basics.en.html
- https://www.debian.org/doc/debian-policy/ch-controlfields.html
- https://www.debian.org/doc/debian-policy/ap-pkg-conffiles.html

Dans le Wiki Debian :

- http://wiki.debian.org/CreateDummyPackage
- http://wiki.debian.org/HowToPackageForDebian

Autres :

- https://www.debian-administration.org/article/336/Rolling_your_own_Debian_packages_part_1