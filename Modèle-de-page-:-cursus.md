Le modèle de page **cursus** produit une vue globale du cursus:

![](images/plan-formation-couleurs.png)

Voici ce que vous mettrez dans l'en-tête:

```
---
layout: cursus
cursus: FPC
semestres: S1,S2,S3,S4,S5,S6
---
```

Dans cet exemple, on définit trois éléments.

- ``layout``: spécifie que le modèle "cursus" sera utilisé pour afficher la page.
- ``cursus``: cette variable est optionnelle. Permet d'afficher un cursus particulier (Duals, Plein-temps, FPC...). Si cette variable n'est pas définie, tous les cours sont affichés.
- ``semestres``: indique les semestres à afficher. Il peut aussi s'agir de semaines, jours...

Voici un exemple de cursus qui n'a pas de semestres, et utilise un affichage de la semaine: 

![](images/exemple-cursus-jours.png)

Pour obtenir cet affichage, on utilise ce code:

```
semestres: Lundi,Mardi,Mercredi,Jeudi,Vendredi
```

## Autres paramètres:

* ``ordre``: le contenu de ce paramètre peut être: `title` (le réglage par défaut), `path` (par nom du fichier, y compris le nom du dossier parent) ou tout autre champ dans les métadonnées des cours: p.ex. `type`, `code`...
* Si on utilise ``ordre`` avec un champ personnalisé, comme ``ordre: type``, l'ordre des types sera toujours alphabétique. Par exemple si un cursus utilise: ``type: science``, ``type: langues``, ``type: arts``, alors l'ordre d'affichage sera: arts, langues, science. Si on veut modifier cet ordre, il est possible de numéroter: ``type: 10-science``, ``type: 20-langues``, ``type: 30-arts``, etc. 
