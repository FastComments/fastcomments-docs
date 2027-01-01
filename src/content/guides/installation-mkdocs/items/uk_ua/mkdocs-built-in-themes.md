У темах `mkdocs` та `readthedocs` немає шаблону для коментарів. Віджет додається шляхом розширення блоку `content` у `main.html`.

У кореневій папці вашого проєкту (папці, що містить `mkdocs.yml`) створіть папку з назвою `overrides`. Вкажіть її як `custom_dir` теми у `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Для теми Read the Docs використовуйте `name: readthedocs`. Встановіть `site_url` на адресу, за якою опубліковано сайт, щоб FastComments отримував повний URL кожної сторінки.

Створіть `overrides/main.html` з наступним вмістом:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Замініть `demo` на ідентифікатор вашого орендаря (tenant ID), який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` виводить оригінальний вміст сторінки теми, а віджет розміщується після нього. Класи `col-md-9 offset-md-3` вирівнюють віджет із колонкою вмісту теми `mkdocs`. У темі `readthedocs` вони не мають ефекту.

Якщо `overrides/main.html` вже існує, додайте блок `content` до наявного файлу.

#### Вибір сторінок

Віджет з'являється на сторінках, які встановлюють `comments: true` у своїй front matter:

[inline-code-attrs-start title = 'Front Matter сторінки'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Щоб показувати коментарі на кожній сторінці, крім тих, що встановлюють `comments: false`, змініть умову у `main.html`:

[inline-code-attrs-start title = 'Умова для всіх сторінок'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Темний режим

Віджет визначає темний фон сторінки під час її завантаження. Якщо `user_color_mode_toggle` увімкнено у темі `mkdocs` і відвідувач змінює колірний режим, віджет змінюється при наступному завантаженні сторінки. Щоб змінити його негайно, викличте функцію `update` віджета, як описано в розділі [Перемикання темного режиму](/guide-customizations-and-configuration.html#has-dark-background-toggle).