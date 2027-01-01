Copia il seguente codice in `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Sostituisci `demo` con il tuo tenant ID, mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se il tuo account si trova nella regione UE, modifica l'indirizzo dello script in `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto di configurazione.

Il template funziona come segue:

- `{% extends "!theme/article.html" %}` estende il template dell'articolo del tema attivo. `{{ super() }}` restituisce l'articolo originale del tema, e il widget viene posizionato dopo di esso.
- La condizione `{% if %}` esclude le bozze e gli articoli che [disattivano i commenti](#pelican-disable-per-article).
- `urlId` identifica il thread di commenti dell'articolo. È impostato sullo slug dell'articolo. Vedi [Slug e Traduzioni](#pelican-slugs-and-translations).
- `url` è l'URL completo dell'articolo, che FastComments utilizza per i link nelle email di notifica e nella pagina di moderazione. È incluso solo quando `SITEURL` è un indirizzo completo.
- Il filtro `tojson` restituisce ogni valore come stringa JavaScript tra virgolette ed escapata, quindi non aggiungere virgolette attorno ad esso.
- La classe `body` dà al widget la larghezza della colonna del contenuto nel tema `notmyidea`.

#### Temi Con una Struttura Diversa

Il codice richiede che il `article.html` del tema definisca un blocco denominato `content`, come fanno i temi inclusi `notmyidea` e `simple`. Se il widget non appare, apri il `article.html` del tema e usa il nome del blocco che contiene l'articolo.

Se il tema non ha un proprio `article.html`, Pelican usa quello del tema `simple`. In tal caso, modifica la prima riga in `{% extends "!simple/article.html" %}`.