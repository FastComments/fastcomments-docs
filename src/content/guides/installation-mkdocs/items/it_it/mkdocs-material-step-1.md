Nella cartella principale del tuo progetto (la cartella che contiene `mkdocs.yml`), crea le seguenti cartelle e file vuoti:

[inline-code-attrs-start title = 'Posizione dei file'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Aggiungi le seguenti impostazioni a `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Unisci queste impostazioni a quelle già presenti nel file. Se `custom_dir` è già impostato, usa la cartella esistente invece di `overrides`.

- `site_url` è l'indirizzo a cui il sito è pubblicato. MkDocs lo usa per generare l'URL completo di ogni pagina, che FastComments utilizza per i link nelle email di notifica e nella pagina di moderazione. Anche il caricamento istantaneo (`navigation.instant`) lo richiede.
- `custom_dir` è la cartella che contiene gli override dei template. I file al suo interno sostituiscono i file del tema con lo stesso percorso.
- I percorsi di `extra_javascript` sono relativi alla cartella `docs`.