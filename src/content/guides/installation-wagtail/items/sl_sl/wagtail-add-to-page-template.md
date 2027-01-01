Wagtail upodobi vsako vrsto strani s predlogo, poimenovano po modelu strani. Model `BlogPage` v aplikaciji z imenom `blog` uporablja `blog/templates/blog/blog_page.html`, razen če model nastavi drugačen `template`.

Odprite predlogo vrste strani, ki naj ima komentarje, in vključite predlogo komentarjev tam, kjer naj se komentarji prikažejo:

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

Preostanek te predloge je zgled. Obdržite svojo označbo in dodajte le vrstico `{% include %}`. Vrstica mora biti znotraj `{% block %}`, ker Django ne izpiše vsebine, ki je zunaj bloka v predlogi, ki razširja drugo predlogo.

Ponovite ta korak za vsako vrsto strani, ki naj ima komentarje. Predlogo vključite enkrat na stran.

Vključena predloga bere spremenljivki `page` in `request` iz predloge strani. Wagtail zagotavlja `page` v vsaki predlogi strani. Spremenljivka `request` zahteva kontekstni procesor `django.template.context_processors.request`, ki je omogočen v projektih, ustvarjenih z `wagtail start`.

Namestite spremembe predlog in odprite objavljeno stran. Pripomoček za komentarje se prikaže tam, kjer je bila predloga vključena.