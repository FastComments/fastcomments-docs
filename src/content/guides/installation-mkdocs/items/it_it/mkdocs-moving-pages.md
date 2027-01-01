Il thread dei commenti di una pagina è identificato dal suo [urlId](/guide-customizations-and-configuration.html#url-id), che i template in questa guida generano dal percorso della pagina. Cambiare il titolo di una pagina o il dominio del sito non influisce sul suo thread.

Il percorso cambia quando rinomini o sposti il file Markdown, o quando modifichi l'impostazione `use_directory_urls`. La pagina caricherà quindi un nuovo thread vuoto. I commenti esistenti restano conservati sotto il percorso precedente.

Per mantenere il thread quando si sposta una pagina, imposta `comments_id` nel front matter della pagina spostata al suo percorso precedente:

[inline-code-attrs-start title = 'Front Matter di una Pagina Spostata'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Il valore deve corrispondere esattamente al precedente `urlId`, incluse le barre iniziale e finale. Per una pagina generata da `docs/guide/install.md`, il valore è `/guide/install/`. Se `use_directory_urls` è `false`, il valore è `/guide/install.html`.

`comments_id` è una proprietà definita dai template in questa guida e non è un'impostazione di MkDocs. Due pagine con lo stesso `comments_id` mostrano lo stesso thread.