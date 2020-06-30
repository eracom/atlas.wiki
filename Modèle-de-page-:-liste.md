Le modèle de page liste produit une liste alphabétique des cours.

Voici ce que vous mettrez dans l'en-tête:

```
---
layout: liste
type: AP
---
```

Dans cet exemple, on définit deux éléments.
* ``layout``: spécifie que le modèle "Liste" sera utilisé pour afficher la page.
* ``type``: cette variable est optionnelle. Elle indique quel type de cours on veut afficher. Si cette variable n'est pas définie, **tous les cours** sont affichés.

Selon le fonctionnement de votre plan de formation, vous déciderez quelle organisation est appropriée. Il peut s'agir par exemple de séparer les cours "AP" (applications professionnelles, en entreprise)" et "EP" (école professionnelle).

## Autres paramètres:

* ``ordre``: le contenu de ce paramètre peut être: `title` (le réglage par défaut), `path` (par nom du fichier, y compris le nom du dossier parent) ou tout autre champ dans les métadonnées des cours: p.ex. `type`, `code`...