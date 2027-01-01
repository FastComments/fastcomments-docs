Темите `mkdocs` и `readthedocs` нямат шаблон за коментари. Уиджетът се добавя чрез разширяване на блока `content` в `main.html`.

В основната папка на вашия проект (папката, която съдържа `mkdocs.yml`), създайте папка с име `overrides`. Задайте я като `custom_dir` на темата в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

За темата Read the Docs използвайте `name: readthedocs`. Задайте `site_url` на адреса, на който сайтът е публикуван, така че FastComments да получава пълния URL на всяка страница.

Създайте `overrides/main.html` със следното съдържание:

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

Заменете `demo` с вашия tenant ID, който е показан в [кода във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` извежда оригиналното съдържание на страницата от темата, а уиджетът се поставя след него. Класовете `col-md-9 offset-md-3` подравняват уиджета с колоната със съдържание на темата `mkdocs`. Те нямат ефект в темата `readthedocs`.

Ако `overrides/main.html` вече съществува, добавете блока `content` към съществуващия файл.

#### Избор на страниците

Уиджетът се появява на страниците, които задават `comments: true` в своя front matter:

[inline-code-attrs-start title = 'Front Matter на страницата'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

За да показвате коментари на всяка страница освен тези, които задават `comments: false`, променете условието в `main.html`:

[inline-code-attrs-start title = 'Условие за всички страници'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Тъмен режим

Уиджетът разпознава тъмен фон на страницата при зареждането ѝ. Ако `user_color_mode_toggle` е активиран в темата `mkdocs` и посетител промени цветовия режим, уиджетът ще се промени при следващото зареждане на страница. За да го промените веднага, извикайте функцията `update` на уиджета, както е описано в [Превключване на тъмен режим](/guide-customizations-and-configuration.html#has-dark-background-toggle).