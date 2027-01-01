Wagtail renderira svaku vrstu stranice pomoću predloška nazvanog po modelu stranice. Model `BlogPage` u aplikaciji nazvane `blog` koristi `blog/templates/blog/blog_page.html`, osim ako model postavi drugačiji `template`.

Otvorite predložak vrste stranice koja treba imati komentare i uključite predložak komentara na mjestu gdje bi se komentari trebali pojaviti:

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

Ostatak ovog predloška je primjer. Zadržite vlastitu oznaku (markup) i dodajte samo redak `{% include %}`. Taj redak mora biti unutar `{% block %}`, jer Django ne ispisuje sadržaj koji se nalazi izvan bloka u predlošku koji proširuje drugi predložak.

Ponovite ovaj korak za svaku vrstu stranice koja treba imati komentare. Uključite predložak jednom po stranici.

Uključeni predložak čita varijable `page` i `request` iz predloška stranice. Wagtail pruža `page` u svakom predlošku stranice. Varijabla `request` zahtijeva kontekstni procesor `django.template.context_processors.request`, koji je omogućen u projektima stvorenima s `wagtail start`.

Implementirajte promjene predloška i otvorite objavljenu stranicu. Widget za komentare pojavljuje se na mjestu gdje je predložak bio uključen.