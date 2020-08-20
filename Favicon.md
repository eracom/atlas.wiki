On peut définir pour son site une [favicon](https://cours-web.ch/divers/favicons/) personnalisée.

Pour cela, il faut:

## 1. Créer l'image

Placer l'image souhaitée dans un dossier, et vérifier quel sera le "chemin" de cette image. Par exemple, si vous créez un dossier "fichiers" et placez dedans une image nommée "icone.png", le nom du chemin sera "fichiers/icone.png".

Le nom du fichier peut être quelconque. Il est recommandé d'utiliser le format PNG, et de lui donner une taille de 192 x 192 pixels.

## 2. Ajouter le code à votre fichier de configuration.

Modifiez le fichier `_config.yml` en ajoutant un élément favicon, indiquant le chemin de l'image, comme dans cet exemple:

```
favicon: fichiers/icone.png
```

La favicon sera ainsi affichée.