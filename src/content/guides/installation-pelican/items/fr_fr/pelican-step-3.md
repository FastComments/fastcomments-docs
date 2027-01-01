Générez le site et démarrez le serveur local depuis le dossier racine du projet :

[inline-code-attrs-start title = 'Prévisualiser le site'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Ouvrez un article à l'adresse `http://localhost:8000/`. Le widget apparaît sous l'article.

L'option `--autoreload` surveille le contenu, le fichier de configuration et le thème. Elle ne surveille pas les dossiers de `THEME_TEMPLATES_OVERRIDES`, donc redémarrez la commande après avoir modifié `theme_overrides/article.html`.

#### SITEURL en développement et en production

Un projet créé avec `pelican-quickstart` possède deux fichiers de configuration :

- `pelicanconf.py` est utilisé pour le développement local et définit `SITEURL = ""`. Le modèle omet alors `url`, et le widget utilise l'adresse de la page dans le navigateur.
- `publishconf.py` est utilisé pour le site publié. Définissez `SITEURL` dans ce fichier avec l'adresse du site, incluant `https://` et sans barre oblique finale.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importe les paramètres de `pelicanconf.py`, il n'est donc pas nécessaire de répéter `THEME_TEMPLATES_OVERRIDES`.

Générez la version de production du site avec `publishconf.py`, puis déployez le dossier `output` avec votre flux de travail habituel :

[inline-code-attrs-start title = 'Générer le site de production'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

Le `urlId` d'un article est identique dans les deux versions, ainsi les commentaires postés dans la prévisualisation locale sont ajoutés au fil de discussion de l'article publié.