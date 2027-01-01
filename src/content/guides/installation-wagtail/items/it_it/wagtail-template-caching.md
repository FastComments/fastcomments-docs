Il template dei commenti genera un `urlId` diverso per ogni pagina. Se viene incluso all'interno di un frammento di template memorizzato nella cache, la chiave della cache deve identificare la pagina. In caso contrario, il frammento memorizzato nella cache per una pagina viene visualizzato anche su altre pagine, e quelle pagine mostrano i commenti della prima pagina.

Il tag `{% wagtailpagecache %}` di Wagtail include la pagina e il sito nella chiave della cache:

[inline-code-attrs-start title = 'Frammento con commenti memorizzato nella cache'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Con `{% wagtailcache %}`, passare l'ID della pagina come argomento aggiuntivo, ad esempio `{% wagtailcache 500 comments page.pk %}`.

Entrambi i tag di Wagtail ignorano la cache nelle anteprime. Il tag `{% cache %}` di Django non lo fa, quindi un'anteprima può memorizzare un frammento senza il widget, che viene poi visualizzato sulla pagina pubblicata. Utilizzare uno dei tag di Wagtail per i frammenti che contengono il template dei commenti, oppure posizionare la riga `{% include %}` al di fuori del frammento memorizzato nella cache.

I commenti vengono caricati dal browser da FastComments, quindi le pagine e i frammenti memorizzati nella cache mostrano i nuovi commenti senza dover essere svuotati.