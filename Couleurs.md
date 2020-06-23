Il est possible de définir les couleurs de votre plan de formation. Un exemple:

![](images/plan-formation-couleurs.png)

## La méthode:

- Créer **une page** qui contiendra la liste des couleurs. Vous pouvez la nommer `couleurs.md` pour plus de clarté. 
- Son bloc de méta-données devra contenir `title: Couleurs`, ainsi qu'une liste de couleurs. Voici un exemple:

```
---
title: Couleurs
couleurs:
  code-DRSOC: LightCyan
  code-DROCO: LightCyan
  type-langues: PaleGreen
  type-sciences: rgb(255,249,184)  
---
```

## Explication

Dans ce code, on définit quatre couleurs spécifiques. Selon la manière dont on a organisé son programme de cours, on aura défini des "types" (cours AP, cours EP...) ou attribué des "codes" (DEFMAL, DRSOC...).

Dans notre exemple, on décide de coloriser en bleu clair (LightCyan) [le cours de *Droit social*](https://raw.githubusercontent.com/eracom/formation-exemple/master/cours/droit-social.md). Ce cours possède un code: DRSOC. Nous utilisons ce code pour lui attribuer une couleur. 

Voici la ligne qui donne la couleur au cours de Droit social:

```
code-DRSOC: LightCyan
```

Cette "règle de couleur" comporte à gauche le "critère de tri", à droite la couleur.

### Les critères de tri:

- Selon le **code** du cours: "code-" suivi du code correspondant. Exemple: `code-DRSOC`.
- Selon le **type** du cours: "type-" suivi du type correspondant. Exemple: `type-langues`.

### La définition des couleurs

Les couleurs peuvent être indiquées dans deux formats:

1. Le nom de la couleur HTML, p.ex. YELLOW, VIOLET, LightCyan... - voir [htmlcolorcodes.com](https://htmlcolorcodes.com/color-names/) pour une liste complète. Ces noms peuvent être écrits en majuscules, minuscules, ou un mélange des deux.
2. Le format RGB, comme dans cet exemple: `rgb(255,249,184)`.

Attention: le format hexadécimal, comme `#9370DB`, ne peut pas être utilisé.
