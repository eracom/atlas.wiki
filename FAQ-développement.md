Voici des points divers concernant le développement.

## Dans le modèle "Cursus", comment est fait le tri?

C'est sur la base du critère `cursus`. Le tri se fait dans cursus-loop.html, ici:

```
{% if item.[{{cursus}}] == semestre %}
```