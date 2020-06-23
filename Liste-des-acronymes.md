Souvent, les cours possèdent un acronyme dans le plan de formation école. 

Par exemple, en filière ID: 

- EPLOIN : Logiciels & Informatique
- APMEIN : Projet médias interactifs

Dans les fiches d'objectif, ces acronymes peuvent être indiqués dans le bloc de métadonnés, sous l'entrée `code` (voir [[Les fiches des cours]]). Exemple:

```
---
title: After Effects 1
layout: cours
code: EPLOIN
---
```

Si on veut que les fiches de cours affichent l'énoncé complet, on peut créer une liste des acronymes. Il faut pour cela créer une page avec le titre "Acronymes".

Voici un exemple de contenu pour cette page:

```
---
layout: default
title: Acronymes
acronymes:
  EPANTE: Anglais technique
  EPARCU: Art & Culture
  EPAUCO: Audiovisuel concept
---

Ce document contient les **acronymes** des cours Interactive Media Designer.
```

La liste peut être aussi longue que souhaitée.

## Le résultat

Voici une fiche de cours qui utilise cette méthode:

![Affichage des acronymes](images/affichage-acronyme.png)

Au lieu de montrer seulement l'acronyme saisi dans la fiche, cette vue montre le terme entier (entre parenthèses).