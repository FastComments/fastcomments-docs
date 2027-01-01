Wagtail renderer hver sidetype med en skabelon opkaldt efter sidemodellen. En `BlogPage`-model i en app ved navn `blog` bruger `blog/templates/blog/blog_page.html`, medmindre modellen angiver en anden `template`.

Åbn skabelonen for den sidetype, der skal have kommentarer, og inkluder kommentarskabelonen dér, hvor kommentarerne skal vises:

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

Resten af denne skabelon er et eksempel. Behold din egen markup og tilføj kun `{% include %}`-linjen. Linjen skal være inde i en `{% block %}`, fordi Django ikke outputter indhold, der ligger uden for en blok i en skabelon, som udvider en anden skabelon.

Gentag dette trin for hver sidetype, der skal have kommentarer. Inkluder skabelonen én gang pr. side.

Den inkluderede skabelon læser variablerne `page` og `request` fra sideskabelonen. Wagtail leverer `page` i enhver sideskabelon. Variablen `request` kræver context processoren `django.template.context_processors.request`, som er aktiveret i projekter oprettet med `wagtail start`.

Udrul skabelonændringerne og åbn en publiceret side. Kommentar-widgetten vises dér, hvor skabelonen blev inkluderet.