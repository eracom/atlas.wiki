La navigation est construite de manière automatique, et va contenir:

- Toutes les pages utilisant le modèle "liste".
- Toutes les pages utilisant le modèle "cursus".

Si on veut personnaliser cela, on peut "surcharger" le code utilisé. Il faut créer le fichier suivant et l'inclure dans son site: `_includes/nav.html`

Voici le code que vous pourriez mettre dans votre `nav.html`, pour avoir un menu personnalisé:

```html
<ul class="page-nav">
  <li>
    <a href="{{ '/about' | relative_url }}" class="btn">À propos</a>
  </li>
  <li>
    <a href="{{ '/cursus-plein-temps' | relative_url }}" class="btn">Cursus Plein-temps</a>
  </li>
  <li>
    <a href="{{ '/contact' | relative_url }}" class="btn">Contact</a>
  </li>
</ul>
```