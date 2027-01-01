Wagtail rendert elk paginatype met een template die vernoemd is naar het paginamodel. Een `BlogPage`-model in een app genaamd `blog` gebruikt `blog/templates/blog/blog_page.html`, tenzij het model een andere `template` instelt.

Open de template van het paginatype dat reacties moet hebben, en voeg de reacties-template toe op de plek waar de reacties moeten verschijnen:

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

De rest van deze template is een voorbeeld. Behoud je eigen markup en voeg alleen de `{% include %}`-regel toe. De regel moet binnen een `{% block %}` staan, omdat Django geen content buiten een block uitvoert in een template die een andere template extend.

Herhaal deze stap voor elk paginatype dat reacties moet hebben. Voeg de template één keer per pagina toe.

De toegevoegde template leest de variabelen `page` en `request` uit de paginatemplate. Wagtail levert `page` in elke paginatemplate. De variabele `request` vereist de contextprocessor `django.template.context_processors.request`, die is ingeschakeld in projecten die zijn aangemaakt met `wagtail start`.

Deploy de template-wijzigingen en open een gepubliceerde pagina. De reactie-widget verschijnt op de plek waar de template is toegevoegd.