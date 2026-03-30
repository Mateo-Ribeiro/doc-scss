# CHAPITRE 4 - LES MIXINS

| [Chapitre précédent - Les variables](./variable.md) | [Chapitre 0 - Sommaire](./summary.md) | [Chapitre suivant - Les fonctions SCSS](./function.md) |
|---|---|---|

Les mixins sont des blocs de code que peuvent être réutilisé avec un contenu différent.

Les mixins se déclarent de la façon siuvante:

```scss
@mixin desktop {
  @media (min-width: 1200px) {
    @content;
  }
}
```

et s'utilisent de la façon suivante:

```scss
@include desktop {
	//contenu de la mixin
}