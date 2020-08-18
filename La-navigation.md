La navigation est construite de manière automatique, et va contenir:

- Toutes les pages utilisant le modèle "liste".
- Toutes les pages utilisant le modèle "cursus".

Si on veut personnaliser cela, on peut définir les pages qui seront dans le menu.

Pour cela il faut modifier le contenu du fichier `_config.yml`. Vous ajoutez un élément "menu" et vous définissez les pages en indiquant leur titre (ce qui se trouve dans le champ "title").

Voici un exemple qui produira un menu avec trois pages:

```
menu:
  - Cours
  - Compétences
  - Processus
```