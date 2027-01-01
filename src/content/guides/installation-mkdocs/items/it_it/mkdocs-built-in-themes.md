I temi `mkdocs` e `readthedocs` non hanno un template per i commenti. Il widget viene aggiunto estendendo il blocco `content` in `main.html`.

Nella cartella principale del tuo progetto (la cartella che contiene `mkdocs.yml`), crea una cartella denominata `overrides`. Impostala come `custom_dir` del tema in `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Per il tema Read the Docs, usa `name: readthedocs`. Imposta `site_url` sull'indirizzo in cui il sito è pubblicato, in modo che FastComments riceva l'URL completo di ogni pagina.

Crea `overrides/main.html` con il seguente contenuto:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Sostituisci `demo` con il tuo tenant ID, che è mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` restituisce il contenuto originale della pagina del tema, e il widget viene posizionato dopo di esso. Le classi `col-md-9 offset-md-3` allineano il widget con la colonna del contenuto del tema `mkdocs`. Non hanno effetto nel tema `readthedocs`.

Se `overrides/main.html` esiste già, aggiungi il blocco `content` al file esistente.

#### Scegli le Pagine

Il widget appare nelle pagine che impostano `comments: true` nel loro front matter:

[inline-code-attrs-start title = 'Front Matter della Pagina'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Per mostrare i commenti su ogni pagina tranne quelle che impostano `comments: false`, modifica la condizione in `main.html`:

[inline-code-attrs-start title = 'Condizione per Tutte le Pagine'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Modalità Scura

Il widget rileva uno sfondo scuro della pagina quando la pagina viene caricata. Se `user_color_mode_toggle` è abilitato nel tema `mkdocs` e un visitatore cambia la modalità colore, il widget cambia al prossimo caricamento della pagina. Per cambiarlo immediatamente, chiama la funzione `update` del widget come descritto in [Attivazione della Modalità Scura](/guide-customizations-and-configuration.html#has-dark-background-toggle).