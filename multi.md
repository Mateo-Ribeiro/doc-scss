# CHAPITRE 8 - LES IMPORTS DE FICHER

| [Chapitre précédent - Les boucles](./loop.md) | [Chapitre 0 - Sommaire](./summary.md) |
|---|---|

Les imports de fichier permettent d'utiliser du code provenant d'un ficher extérieur. Il existe 2 types d'import en SCSS:
- les imports **use**
- les imports **forward**

Les imports **use** permettent d'utiliser du code dans le fichier actuel

Les imports **forward** permettent de faire une passerelle entre un fichier extérieur et un fichier qui veut importer le fichier actuel. Un import **forward** ne *permet pas* d'utiliser le code dans le fichier actuel.

Les imports **use** se font de la façon suivante:

```scss
@use "import";
```

Les imports **forward** se font de la façon suivante:

```scss
@forward "import"
```