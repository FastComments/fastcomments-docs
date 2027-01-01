Le modèle de l'étape 2 affiche le widget sur les pages où la propriété `comments` est `true`.

#### Une seule page

Ajoutez `comments: true` au front matter en haut du fichier Markdown de la page :

[inline-code-attrs-start title = 'Front Matter de la page'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Toutes les pages d'un dossier

Le plugin meta applique le front matter à chaque page d'un dossier et de ses sous-dossiers. Il est inclus avec Material for MkDocs 9.6.0 et versions ultérieures. Activez-le dans `mkdocs.yml` :

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs active le plugin `search` par défaut uniquement lorsque le paramètre `plugins` est absent, donc listez `search` explicitement pour conserver la barre de recherche.

Créez un fichier nommé `.meta.yml` dans le dossier, par exemple `docs/guides/.meta.yml` :

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Pour désactiver les commentaires sur une page du dossier, définissez `comments: false` dans le front matter de cette page.

#### Toutes les pages

Pour afficher les commentaires sur chaque page sans le plugin meta, remplacez la première ligne de `overrides/partials/comments.html` par ce qui suit :

[inline-code-attrs-start title = 'Condition pour toutes les pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Les pages qui définissent `comments: false` dans leur front matter n'affichent pas le widget. Les pages de liste d'articles générées par le plugin blog utilisent un modèle qui n'inclut pas le partial des commentaires, donc le widget apparaît sur les articles de blog et non sur les listes.

#### Prévisualiser le site

Démarrez le serveur local avec `mkdocs serve` et ouvrez une page où les commentaires sont activés. Le widget apparaît sous le contenu de la page.

La prévisualisation locale et le site publié utilisent le même `urlId` pour une page, donc les commentaires postés dans la prévisualisation sont ajoutés au fil de discussion de la page publiée.