On peut restreindre les accès aux fiches, selon la logique suivante:

Il peut être souhaitable de rendre accessible la vue d'ensemble d'un plan de formation, mais pas les contenus détaillés des fiches.

Pour cela, il faut définir dans le fichier `_config.yml` un paramètre nommé `access_admin`. La valeur que vous lui attribuez sera votre "mot de passe".

```
access_admin: password
```

Si ce mot de passe est défini:
- Les liens sur les pages cursus ne sont pas cliquables.
- Le nombre de périodes n'est pas affiché sur les pages cursus.

Pour avoir l'accès complet: il est nécessaire d'ajouter la variable `?vue=password` à la fin des URL (avec le mot de passe correct).