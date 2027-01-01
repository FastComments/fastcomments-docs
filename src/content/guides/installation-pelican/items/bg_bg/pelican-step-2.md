Копирайте следния код в `theme_overrides/article.html`:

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

Заменете `demo` с вашия tenant ID, който е показан в [кодовия фрагмент във вашия FastComments акаунт](https://fastcomments.com/auth/my-account/get-acct-code).

Ако акаунтът ви е в EU региона, сменете адреса на скрипта с `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавете `region: 'eu'` към конфигурационния обект.

Шаблонът работи по следния начин:

- `{% extends "!theme/article.html" %}` разширява шаблона за статия на активната тема. `{{ super() }}` извежда оригиналната статия на темата, а уиджетът се поставя след нея.
- Условието `{% if %}` пропуска черновите и статиите, които [изключват коментарите](#pelican-disable-per-article).
- `urlId` идентифицира нишката с коментари на статията. Той е зададен на slug на статията. Вижте [Slugs и преводи](#pelican-slugs-and-translations).
- `url` е пълният URL на статията, който FastComments използва за връзки в имейлите за известия и на страницата за модериране. Той се включва само когато `SITEURL` е пълен адрес.
- Филтърът `tojson` извежда всяка стойност като низ в кавички с екранирани символи, затова не добавяйте кавички около него.
- Класът `body` дава на уиджета широчината на колоната със съдържание в темата `notmyidea`.

#### Теми с различна структура

Кодът изисква `article.html` на темата да дефинира блок с име `content`, както правят включените теми `notmyidea` и `simple`. Ако уиджетът не се появи, отворете `article.html` на темата и използвайте името на блока, който съдържа статията.

Ако темата няма собствен `article.html`, Pelican използва този от темата `simple`. В този случай сменете първия ред с `{% extends "!simple/article.html" %}`.