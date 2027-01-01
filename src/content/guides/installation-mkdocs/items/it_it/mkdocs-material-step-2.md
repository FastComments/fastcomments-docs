Material for MkDocs include il template `partials/comments.html` alla fine del contenuto della pagina. La versione originale di questo file nel tema è vuota.

Copia il seguente codice in `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Il template genera un'intestazione, tradotta dal tema nella lingua del sito, e un contenitore vuoto. L'attributo `data-page` del contenitore contiene i valori per la pagina corrente:

- `urlId` identifica il thread di commenti della pagina. È il percorso della pagina all'interno del sito, ad esempio `/guide/install/`, oppure `/` per la homepage. Una pagina può impostare un valore diverso con `comments_id`, come descritto in [Spostare o Rinominare le Pagine](#mkdocs-moving-pages).
- `url` è l'URL completo della pagina, generato da `site_url`.
- `pageTitle` è il titolo mostrato per la pagina negli strumenti di moderazione.

Il filtro `tojson` effettua l'escape dei valori, così le virgolette in un titolo non rompono il markup. Mantieni gli apici singoli attorno al valore di `data-page`, perché il JSON contiene virgolette doppie.

`page.url` non include il percorso impostato in `site_url`. Se pubblichi più copie della documentazione con lo stesso account FastComments, ad esempio una cartella per versione, le pagine con lo stesso percorso condividono un thread. Per separarle, aggiungi un prefisso al valore, ad esempio `"/v2/" ~ page.url`.