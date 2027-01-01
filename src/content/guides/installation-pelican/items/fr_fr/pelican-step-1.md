Dans le dossier racine de votre projet (le dossier qui contient `pelicanconf.py`), créez un dossier nommé `theme_overrides`. À l'intérieur, créez un fichier nommé `article.html` :

[inline-code-attrs-start title = 'Emplacement des fichiers'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Ajoutez le dossier à `pelicanconf.py` :

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

La valeur doit être une liste. Pelican recherche les templates dans les dossiers listés avant de chercher dans le dossier `templates` du thème.

Un chemin relatif est résolu à partir du dossier dans lequel la commande `pelican` est exécutée, donc lancez la commande depuis le dossier racine du projet.