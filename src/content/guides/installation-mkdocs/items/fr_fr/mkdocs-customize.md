Les options de style et de configuration du widget sont décrites dans la [Documentation de personnalisation](/guide-customizations-and-configuration.html).

Avec Material for MkDocs, les options de configuration sont ajoutées à l'objet `config` dans `docs/javascripts/fastcomments.js`. Avec les thèmes `mkdocs` et `readthedocs`, elles sont ajoutées à l'objet passé à `window.FastCommentsUI` dans `overrides/main.html`.

Reconstruisez et redéployez le site après avoir modifié l'un de ces fichiers.