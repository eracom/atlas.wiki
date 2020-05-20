Le modèle de page **cursus** produit une vue globale du cursus.

Voici ce que vous mettrez dans l'en-tête:

```
---
layout: cursus
formation: FPC
semestres: S1,S2,S3,S4,S5,S6
---
```

Dans cet exemple, on définit trois éléments.

- ``layout``: spécifie que le modèle "cursus" sera utilisé pour afficher la page.
- ``formation``: cette variable est optionnelle. Permet d'afficher le cursus d'une certaine formation. Si cette variable n'est pas définie, tous les cours sont affichés.
- ``semestres``: indique les semestres à afficher.
