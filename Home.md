Cette documentation explique comment utiliser le système Atlas, un outil pour gérer des **plans de formation**. 

## Le principe:

**Chaque cours** est décrit dans un fichier texte.

![Fichiers texte](images/fiches-cours.jpg)

Le système permet de générer **des vues d'ensemble** du programme de formation.

![Exemple de vue d'ensemble](images/plan-formation-imd-exemple.jpg)


## Informations pour l'utilisation

1. [Démarrer](D%C3%A9marrer) : les réflexions à mener pour organiser vos fichiers.
2. [Les fiches des cours](Les-fiches-des-cours)
3. [Les modèles de page](https://github.com/eracom/atlas/wiki/Les-mod%C3%A8les-de-page) (pour produire des vues d'ensemble)
4. [La navigation](https://github.com/eracom/atlas/wiki/La-navigation)

## Une vidéo explicative

https://www.youtube.com/watch?v=5RT4l1X9xG4

## Voir un exemple

Un exemple de plan de formation utilisant Atlas:

- https://github.com/eracom/formation-exemple

## FAQ

### Qu'est-ce que Jekyll?

**Jekyll** est un "générateur de sites statique": un outil pour créer des sites à partir de simples fichiers texte. Le contenu peut être formaté en **[Markdown](https://cours-web.ch/divers/markdown/)**. Les modèles de page sont codés en syntaxe **[Liquid](https://shopify.github.io/liquid/)** (langage de templating open-source créé par Shopify). La documentation officielle de Jekyll: [La documentation officielle de Jekyll: https://jekyllrb.com/](https://jekyllrb.com/)

### Une modification ne me convient pas, peut-on revenir à une version plus ancienne d'Atlas?

Oui. Dans le fichier `_config.yml`, au lieu de définir `remote_theme: eracom/atlas`, on peut spécifier une branche ou un [commit](https://github.com/eracom/atlas/commits/master) précis. P.ex. `remote_theme: eracom/atlas@bf2fdb1`.