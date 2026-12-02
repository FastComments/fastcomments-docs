Hexo charge tous les fichiers JavaScript du dossier `scripts` du site lors de l'initialisation.

Dans le dossier racine de votre site Hexo (le dossier qui contient `_config.yml`), créez un dossier nommé `scripts` s'il n'existe pas. À l'intérieur, créez un fichier nommé `fastcomments.js` :

[inline-code-attrs-start title = 'Emplacement du fichier'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Utilisez le dossier `scripts` du site, et non un dossier à l'intérieur du thème, afin que le fichier soit conservé lorsque le thème est mis à jour ou remplacé.