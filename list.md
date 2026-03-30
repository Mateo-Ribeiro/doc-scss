# CHAPITRE 6 - LES COLLECTIONS: LISTE ET MAP

| [Chapitre précédent - Les fonction SCSS](./function.md) | [Chapitre 0 - Sommaire](./summary.md) | [Chapitre suivant - Les boucles](./loop.md) |
|---|---|---|

Les listes et les maps sont des variables contenant plusieurs valeurs.

La différence entre les listes et les maps est que les listes ne contiennent que des valeurs, contrairement aux maps qui contienne un couple clé:valeur.

Les listes se déclarent et s'utilisent de la façon suivante:

```scss
$tailles: 8px, 16px, 24px, 32px;

// Accès par index (commence à 1)
$premiere: nth($tailles, 1); // 8px
$longueur: length($tailles); // 4
```

Les maps se déclarent et s'utilisent de la façon suivante:

```scss
$couleurs: (
  'primaire': #3498db,
  'secondaire': #2ecc71,
  'danger': #e74c3c,
);

// Accès
$c: map-get($couleurs, 'primaire');
```