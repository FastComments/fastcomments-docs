Wagtail приказује сваки тип странице помоћу шаблона названог по моделу странице. Модел `BlogPage` у апликацији названој `blog` користи `blog/templates/blog/blog_page.html`, осим ако модел не постави другачији `template`.

Отворите шаблон типа странице који треба да има коментаре и укључите шаблон за коментаре на месту где коментари треба да се појаве:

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

Остатак овог шаблона је пример. Задржите сопствени markup и додајте само линију `{% include %}`. Линија мора бити унутар `{% block %}`, јер Django не приказује садржај који је ван блока у шаблону који проширује други шаблон.

Поновите овај корак за сваки тип странице који треба да има коментаре. Укључите шаблон једном по страници.

Укључени шаблон чита променљиве `page` и `request` из шаблона странице. Wagtail обезбеђује `page` у сваком шаблону странице. Променљива `request` захтева context processor `django.template.context_processors.request`, који је омогућен у пројектима креираним са `wagtail start`.

Применимите измене шаблона и отворите објављену страницу. Виџет за коментаре појављује се на месту где је шаблон укључен.