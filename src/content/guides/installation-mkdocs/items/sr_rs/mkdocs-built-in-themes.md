Теме `mkdocs` и `readthedocs` немају шаблон за коментаре. Виџет се додаје проширењем `content` блока у `main.html`.

У основном директоријуму вашег пројекта (директоријум који садржи `mkdocs.yml`), направите директоријум под називом `overrides`. Поставите га као `custom_dir` теме у `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

За тему Read the Docs, користите `name: readthedocs`. Поставите `site_url` на адресу на којој је сајт објављен, тако да FastComments прима пун URL сваке странице.

Направите `overrides/main.html` са следећим садржајем:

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

Замените `demo` са вашим ID-јем закупца (tenant ID), који је приказан у [делу кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` приказује оригинални садржај странице теме, а виџет се поставља након њега. Класе `col-md-9 offset-md-3` поравнавају виџет са колоном садржаја теме `mkdocs`. У теми `readthedocs` оне немају ефекта.

Ако `overrides/main.html` већ постоји, додајте `content` блок у постојећу датотеку.

#### Избор страница

Виџет се појављује на страницама које постављају `comments: true` у свом front matter делу:

[inline-code-attrs-start title = 'Front Matter странице'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Да бисте приказали коментаре на свакој странице осим оних које постављају `comments: false`, промените услов у `main.html`:

[inline-code-attrs-start title = 'Услов за све странице'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Тамни режим

Виџет открива тамну позадину странице при њеном учитавању. Ако је `user_color_mode_toggle` омогућен у теми `mkdocs` и посетилац промени режим боја, виџет се мења при следећем учитавању странице. Да бисте га променили одмах, позовите функцију `update` виџета као што је описано у [Пребацивање тамног режима](/guide-customizations-and-configuration.html#has-dark-background-toggle).