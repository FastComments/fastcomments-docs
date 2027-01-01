Le fil de commentaires d'une page est identifié par son [urlId](/guide-customizations-and-configuration.html#url-id), que les modèles de ce guide génèrent à partir du chemin de la page. Changer le titre d'une page ou le domaine du site n'affecte pas son fil.

Le chemin change lorsque vous renommez ou déplacez le fichier Markdown, ou lorsque vous modifiez le paramètre `use_directory_urls`. La page charge alors un nouveau fil vide. Les commentaires existants sont conservés sous le chemin précédent.

Pour conserver le fil lors du déplacement d'une page, définissez `comments_id` dans le front matter de la page déplacée avec son chemin précédent :

[inline-code-attrs-start title = 'Front Matter d\'une page déplacée'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

La valeur doit correspondre exactement au `urlId` précédent, y compris les barres oblices de début et de fin. Pour une page générée à partir de `docs/guide/install.md`, la valeur est `/guide/install/`. Si `use_directory_urls` est `false`, la valeur est `/guide/install.html`.

`comments_id` est une propriété définie par les modèles de ce guide et n'est pas un paramètre MkDocs. Deux pages avec le même `comments_id` affichent le même fil.