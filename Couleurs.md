Il est possible de définir les couleurs de votre plan de formation. Un exemple:

![](images/plan-formation-couleurs.png)

La méthode:

- Créer une page qui contiendra ces couleurs. Vous pouvez la nommer `couleurs.md` pour plus de clarté. 
- Son bloc de méta-données devra contenir `title: Couleurs`, ainsi qu'une liste de couleurs. Voir [ce fichier pour un exemple](https://raw.githubusercontent.com/eracom/formation-exemple/master/couleurs.md).

## Exemple:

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

## Explication: 

Dans ce code, on définit quatre couleurs spécifiques. En fonction de la manière dont on a organisé son programme de cours, on a défini des "types" (cours AP, cours EP...) ou attribué des codes.

Dans notre exemple, on décide de coloriser en bleu clair (LightCyan)