Скопіюйте наступний код у `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Замініть `demo` на ідентифікатор вашого орендаря (tenant ID), який показано у [фрагменті коду у вашому обліковому записі FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Якщо ваш обліковий запис знаходиться в регіоні ЄС, змініть адресу скрипту на `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` і додайте `region: 'eu'` до об'єкта конфігурації.

Шаблон працює так:

- `{% extends "!theme/article.html" %}` розширює шаблон статті активної теми. `{{ super() }}` виводить оригінальну статтю теми, а віджет розміщується після неї.
- Умова `{% if %}` пропускає чернетки та статті, у яких [вимкнено коментарі](#pelican-disable-per-article).
- `urlId` ідентифікує гілку коментарів статті. Він встановлюється на slug статті. Дивіться [Slugs and Translations](#pelican-slugs-and-translations).
- `url` — це повна URL-адреса статті, яку FastComments використовує для посилань у листах сповіщень і на сторінці модерації. Вона включається лише тоді, коли `SITEURL` є повною адресою.
- Фільтр `tojson` виводить кожне значення як рядок JavaScript у лапках з екрануванням, тому не додавайте лапки навколо нього.
- Клас `body` надає віджету ширину колонки контенту в темі `notmyidea`.

#### Теми з іншою структурою

Код вимагає, щоб `article.html` теми визначав блок з назвою `content`, як це роблять включені теми `notmyidea` та `simple`. Якщо віджет не з'являється, відкрийте `article.html` теми та використайте назву блоку, який містить статтю.

Якщо тема не має власного `article.html`, Pelican використовує файл із теми `simple`. У такому разі змініть перший рядок на `{% extends "!simple/article.html" %}`.