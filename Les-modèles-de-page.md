Ceci est une explication des modèles de page du thème Atlas.

## Le principe des pages 

Les pages sont de simples fichiers de texte. Pour obtenir certains éléments de mise en page comme des titres, des listes "à puce", des images, des liens, on utilise le langage Markdown. Voici une page avec [plus d'infos sur la syntaxe markdown](https://cours-web.ch/divers/markdown/). 

Le nom des fichiers devra se terminer par `.md` (md signifie "Markdown").

### Le bloc de code Front-Matter

En tête de page, on peut définir un en-tête qui contient des "métadonnées". Ce bloc est délimité par des doubles tirets: "--". Exemple:

```
---
layout: cours-liste
type: AP
---
```

Dans cet exemple, on définit deux éléments.  
"layout": spécifie quel modèle sera utilisé pour la mise en page. Chaque modèle a ses particularités.  
"type": c'est une variable indiquant au modèle "cours-liste" quel type de cours on veut lister.

## Les modèles de page disponibles

- default : le modèle standard, qui s'applique par défaut quand on ne définit pas "layout".
- cours : produit la vue d'une fiche de cours. 
- liste : produit une liste de tous les cours. peuvent être "filtrés" par type.
- cursus : produit une vue du cursus par semestre, pour un certain type d'élèves (p.ex. Dual, Plein-temps, FPC).

## Liens et ressources

- La documentation officielle de Jekyll: https://jekyllrb.com/