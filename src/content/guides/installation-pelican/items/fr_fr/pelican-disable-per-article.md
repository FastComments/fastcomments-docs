Pelican met des métadonnées personnalisées à disposition des templates. Le template de ce guide lit un champ de métadonnées nommé `comments` et omet le widget lorsque sa valeur est `false`.

Dans un article Markdown, ajoutez le champ aux métadonnées en haut du fichier :

[inline-code-attrs-start title = 'Article Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Dans un article reStructuredText, utilisez la syntaxe de liste de champs :

[inline-code-attrs-start title = 'Article reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Désactiver les commentaires retire le widget de l'article. Les commentaires existants ne sont pas supprimés, et ils réapparaissent si le champ est retiré.

Pour désactiver les commentaires par défaut, définissez le champ dans `DEFAULT_METADATA` dans `pelicanconf.py`, et ajoutez `Comments: true` à chaque article devant avoir des commentaires :

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]