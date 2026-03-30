# CHAPITRE 5 - LES FONCTIONS SCSS

| [Chapitre précédent - Les mixins](./mixin.md) | [Chapitre 0 - Sommaire](./summary.md) | [Chapitre suivant - Les collections: liste et map](./list.md) |
|---|---|---|

Les fonctions SCSS sont des morceaux de code réutilisable contenant de la logique. une fonction peut avoir un ou plusieur paramètre.

les fonctions se déclarent de la façon suivante:

```scss
@function rem($px) {
  @return $px / 16px * 1rem;
}
```

Et s'utilisent de la façon suivante:

```scss
color: lighten(#3498db, 10%);
```