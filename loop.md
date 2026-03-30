# CHAPITRE 7 - LES BOUCLES

| [Chapitre précédent - Les collections: liste et map](./list.md) | [Chapitre 0 - Sommaire](./summary.md) | [Chapitre suivant - Les imports de fichier](./multi.md) |
|---|---|---|

Les boucles sont des répétions de morceux de code jusqu'à l'acomplissement d'un nombre prédefinit d'itération.

Il existe 2 types de boucle en SCSS:
- les boucles **for**
- les boucles **each**

Les boucles **for** se déclarent de la façon suivante:

```scss
// De 1 à 4 (inclus)
@for $i from 1 through 4 {
  .col-#{$i} {
    width: 25% * $i;
  }
}
```

Les boucles **each** se déclarent de la  façon suivante:

```scss
// Sur une liste
$couleurs: rouge, bleu, vert;

@each $couleur in $couleurs {
  .texte-#{$couleur} {
    color: $couleur;
  }
}

// Sur une map
$icones: (
  'home': '🏠',
  'user': '👤',
);

@each $nom, $icone in $icones {
  .icon-#{$nom}::before {
    content: $icone;
  }
}
```