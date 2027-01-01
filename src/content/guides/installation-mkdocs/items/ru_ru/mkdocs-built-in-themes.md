В темах `mkdocs` и `readthedocs` нет шаблона для комментариев. Виджет добавляется путём расширения блока `content` в `main.html`.

В корневой папке вашего проекта (папке, содержащей `mkdocs.yml`) создайте папку с именем `overrides`. Укажите её как `custom_dir` темы в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Для темы Read the Docs используйте `name: readthedocs`. Установите `site_url` на адрес, по которому опубликован сайт, чтобы FastComments получал полный URL каждой страницы.

Создайте `overrides/main.html` со следующим содержимым:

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

Замените `demo` на ID вашего арендатора (tenant ID), который отображается в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` выводит исходное содержимое страницы темы, а виджет размещается после него. Классы `col-md-9 offset-md-3` выравнивают виджет по колонке контента темы `mkdocs`. В теме `readthedocs` они не дают никакого эффекта.

Если `overrides/main.html` уже существует, добавьте блок `content` в существующий файл.

#### Выбор страниц

Виджет отображается на страницах, которые устанавливают `comments: true` в своей front matter:

[inline-code-attrs-start title = 'Front Matter страницы'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Чтобы показывать комментарии на всех страницах, кроме тех, где установлено `comments: false`, измените условие в `main.html`:

[inline-code-attrs-start title = 'Условие для всех страниц'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Тёмный режим

Виджет определяет тёмный фон страницы при её загрузке. Если `user_color_mode_toggle` включён в теме `mkdocs` и посетитель меняет цветовой режим, виджет изменится при следующей загрузке страницы. Чтобы изменить его немедленно, вызовите функцию `update` виджета, как описано в разделе [Переключение тёмного режима](/guide-customizations-and-configuration.html#has-dark-background-toggle).