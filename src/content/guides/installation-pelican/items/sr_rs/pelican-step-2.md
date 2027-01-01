Копирајте следећи код у `theme_overrides/article.html`:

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

Замените `demo` са ИД-ијем вашег тенанта, који је приказан у [делу кода у вашем FastComments налогу](https://fastcomments.com/auth/my-account/get-acct-code).

Ако је ваш налог у ЕУ региону, промените адресу скрипте у `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и додајте `region: 'eu'` у конфигурациони објекат.

Шаблон ради на следећи начин:

- `{% extends "!theme/article.html" %}` проширује шаблон чланка активне теме. `{{ super() }}` приказује оригинални чланак теме, а виџет се поставља након њега.
- Услов `{% if %}` изоставља нацрте и чланке који [искључују коментаре](#pelican-disable-per-article).
- `urlId` идентификује нит коментара чланка. Поставља се на слаг чланка. Погледајте [Слагови и преводи](#pelican-slugs-and-translations).
- `url` је пуна URL адреса чланка, коју FastComments користи за везе у имейл нотификацијама и на страници за модерацију. Укључена је само када је `SITEURL` пуна адреса.
- Филтер `tojson` приказује сваку вредност као наведен и ескапован JavaScript стринг, тако да не додајте наводнике око њега.
- Класа `body` даје виџету ширину колоне садржаја у теми `notmyidea`.

#### Теме са другачијом структуром

Код захтева да тема у `article.html` дефинише блок под називом `content`, као што то чине укључене теме `notmyidea` и `simple`. Ако се виџет не појављује, отворите `article.html` теме и користите назив блока који садржи чланак.

Ако тема нема сопствени `article.html`, Pelican користи онај из теме `simple`. У том случају, промените прву линију у `{% extends "!simple/article.html" %}`.