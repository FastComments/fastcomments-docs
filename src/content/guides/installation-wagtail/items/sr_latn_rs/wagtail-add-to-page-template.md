Wagtail renderuje svaki tip stranice pomoću šablona nazvanog po modelu stranice. Model `BlogPage` u aplikaciji nazvanoj `blog` koristi `blog/templates/blog/blog_page.html`, osim ako model ne postavi drugačiji `template`.

Otvorite šablon tipa stranice koji treba da ima komentare, i uključite šablon za komentare na mestu gde komentari treba da se pojave:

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

Ostatak ovog šablona je primer. Zadržite svoj markup i dodajte samo liniju `{% include %}`. Linija mora biti unutar `{% block %}`, jer Django ne prikazuje sadržaj koji je van bloka u šablonu koji nasleđuje drugi šablon.

Ponovite ovaj korak za svaki tip stranice koji treba da ima komentare. Uključite šablon jednom po stranici.

Uključeni šablon čita promenljive `page` i `request` iz šablona stranice. Wagtail obezbeđuje `page` u svakom šablonu stranice. Promenljiva `request` zahteva `django.template.context_processors.request` context processor, koji je omogućen u projektima kreiranim pomoću `wagtail start`.

Primite promene šablona i otvorite objavljenu stranicu. Vidžet za komentare pojavljuje se na mestu gde je šablon bio uključen.