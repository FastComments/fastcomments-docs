Wagtail renderuje każdy typ strony za pomocą szablonu nazwanego od modelu strony. Model `BlogPage` w aplikacji o nazwie `blog` używa `blog/templates/blog/blog_page.html`, chyba że model ustawia inny `template`.

Otwórz szablon typu strony, który ma mieć komentarze, i dołącz szablon komentarzy w miejscu, gdzie mają się pojawiać:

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

Reszta tego szablonu jest przykładem. Zachowaj własne znaczniki i dodaj tylko linię `{% include %}`. Linia musi znajdować się wewnątrz `{% block %}`, ponieważ Django nie wyprowadza zawartości znajdującej się poza blokiem w szablonie, który rozszerza inny szablon.

Powtórz ten krok dla każdego typu strony, który ma mieć komentarze. Dołącz szablon raz na stronę.

Dołączony szablon odczytuje zmienne `page` i `request` z szablonu strony. Wagtail udostępnia `page` w każdym szablonie strony. Zmienna `request` wymaga procesora kontekstu `django.template.context_processors.request`, który jest włączony w projektach utworzonych za pomocą `wagtail start`.

Wdróż zmiany szablonu i otwórz opublikowaną stronę. Widżet komentarzy pojawi się w miejscu, gdzie szablon został dołączony.