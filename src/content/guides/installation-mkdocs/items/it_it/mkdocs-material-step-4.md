Il template del Passo 2 mostra il widget sulle pagine dove la proprietà `comments` è `true`.

#### Una singola pagina

Aggiungi `comments: true` al front matter in cima al file Markdown della pagina:

[inline-code-attrs-start title = 'Front Matter della pagina'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Tutte le pagine in una cartella

Il plugin meta applica il front matter a ogni pagina di una cartella e delle sue sottocartelle. È incluso in Material for MkDocs 9.6.0 e versioni successive. Abilitalo in `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs abilita il plugin `search` per impostazione predefinita solo quando l'impostazione `plugins` è assente, quindi elenca `search` esplicitamente per mantenere la barra di ricerca.

Crea un file denominato `.meta.yml` nella cartella, ad esempio `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Per disattivare i commenti per una singola pagina nella cartella, imposta `comments: false` nel front matter di quella pagina.

#### Tutte le pagine

Per mostrare i commenti su ogni pagina senza il plugin meta, sostituisci la prima riga di `overrides/partials/comments.html` con la seguente:

[inline-code-attrs-start title = 'Condizione per tutte le pagine'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Le pagine che impostano `comments: false` nel loro front matter non mostrano il widget. Le pagine di elenco dei post generate dal plugin blog utilizzano un template che non include la partial dei commenti, quindi il widget appare nei post del blog e non negli elenchi.

#### Anteprima del sito

Avvia il server locale con `mkdocs serve` e apri una pagina con i commenti abilitati. Il widget appare sotto il contenuto della pagina.

L'anteprima locale e il sito pubblicato utilizzano lo stesso `urlId` per una pagina, quindi i commenti pubblicati nell'anteprima vengono aggiunti al thread della pagina pubblicata.