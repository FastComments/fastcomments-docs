Wagtail renderizza ogni tipo di pagina con un template che prende il nome dal modello della pagina. Un modello `BlogPage` in un'app chiamata `blog` utilizza `blog/templates/blog/blog_page.html`, a meno che il modello non imposti un `template` diverso.

Apri il template del tipo di pagina che deve avere i commenti e includi il template dei commenti nel punto in cui i commenti devono apparire:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

Il resto di questo template è un esempio. Mantieni il tuo markup e aggiungi solo la riga `{% include %}`. La riga deve trovarsi all'interno di un `{% block %}`, perché Django non restituisce il contenuto che si trova fuori da un blocco in un template che estende un altro template.

Ripeti questo passaggio per ogni tipo di pagina che deve avere i commenti. Includi il template una volta per pagina.

Il template incluso legge le variabili `page` e `request` dal template della pagina. Wagtail fornisce `page` in ogni template di pagina. La variabile `request` richiede il context processor `django.template.context_processors.request`, che è abilitato nei progetti creati con `wagtail start`.

Distribuisci le modifiche al template e apri una pagina pubblicata. Il widget dei commenti apparirà nel punto in cui il template è stato incluso.