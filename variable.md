# Chapitre 3 - LES VARIABLES SCSS

| [Chapitre précédent - Instalation du préprocesseur SASS/SCSS et syntaxe simple](./syntax.md) | [Chapitre 0 - Sommaire](./summary.md) | [Chapitre suivant - Les mixins](./mixin.md) |
|---|---|---|

Les variables SCSS permet de réutiliser une valeur tout en gardant l'avantage de n'avoir à changer qu'une seule valeur.

Les variables se déclarent de la façon suivante:

```scss
$ma-variable: 16px;
```

et s'utilisent de la façon suivante:

```scss
body{
	gap:$ma-variable;
}
```