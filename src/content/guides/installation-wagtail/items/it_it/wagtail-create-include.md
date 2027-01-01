Crea un template che contenga solo il codice del widget, in modo che più tipi di pagina possano utilizzarlo. In un progetto creato con `wagtail start mysite`, i template a livello di progetto si trovano in `mysite/templates/`. Crea `mysite/templates/includes/fastcomments.html` con il seguente contenuto:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Sostituisci `demo` con il tuo tenant ID, visibile nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se il tuo account FastComments si trova nella regione UE, carica lo script da `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto di configurazione.

#### Valori nel Template

- `page.pk` è l'ID della pagina. Viene usato come [urlId](/guide-customizations-and-configuration.html#url-id), che identifica il thread di commenti. Il thread resta collegato alla pagina quando il suo slug cambia.
- `fullpageurl` restituisce l'URL assoluto della pagina. FastComments lo usa nelle email di notifica e nei link di moderazione.
- `page.title` viene memorizzato insieme al thread per l'uso negli strumenti di moderazione.

Il filtro `stringformat:"s"` restituisce l'ID senza formattazione numerica. Con l'impostazione `USE_THOUSAND_SEPARATOR` di Django abilitata, `{{ page.pk }}` può essere visualizzato come `1,234`, il che cambierebbe l'identità del thread. Il filtro `escapejs` effettua l'escape di virgolette e altri caratteri, così che un titolo o un URL non possano interrompere la stringa JavaScript.

#### Hostname del Sito

Wagtail costruisce l'URL assoluto a partire da `Hostname` e `Port` del record del sito, modificabile nell'admin di Wagtail in `Settings` → `Sites`. Un nuovo progetto Wagtail ha un record di sito con hostname `localhost`. Imposta l'hostname sul tuo dominio e la porta su `443` se il sito usa HTTPS. Con qualsiasi altra porta, Wagtail genera URL che iniziano con `http://`.

Wagtail non restituisce alcun URL per una pagina che non appartiene a nessun record di sito. In quel caso il template omette `url`.

#### Anteprime

Wagtail imposta `request.is_preview` su true quando un editor visualizza l'anteprima di una pagina, e il template non genera il widget nelle anteprime. Una nuova pagina non ancora salvata non ha un ID, quindi la sua anteprima non ha un thread da caricare. Usa la pagina pubblicata per verificare il widget.