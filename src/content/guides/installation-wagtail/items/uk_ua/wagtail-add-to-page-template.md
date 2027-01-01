Wagtail рендерить кожен тип сторінки за допомогою шаблону, названого за моделлю сторінки. Модель `BlogPage` у застосунку з назвою `blog` використовує `blog/templates/blog/blog_page.html`, якщо модель не задає інший `template`.

Відкрийте шаблон типу сторінки, який повинен мати коментарі, та додайте шаблон коментарів там, де вони мають з'являтися:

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

Решта цього шаблону є прикладом. Збережіть власну розмітку та додайте лише рядок `{% include %}`. Цей рядок має бути всередині `{% block %}`, оскільки Django не виводить вміст, що знаходиться поза блоком, у шаблоні, який розширює інший шаблон.

Повторіть цей крок для кожного типу сторінки, який повинен мати коментарі. Додайте шаблон один раз на сторінку.

Включений шаблон зчитує змінні `page` та `request` із шаблону сторінки. Wagtail надає `page` у кожному шаблоні сторінки. Змінна `request` потребує контекстного процесора `django.template.context_processors.request`, який увімкнено в проєктах, створених за допомогою `wagtail start`.

Розгорніть зміни шаблону та відкрийте опубліковану сторінку. Віджет коментарів з'явиться там, де було включено шаблон.