Скопируйте следующий код в `theme_overrides/article.html`:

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

Замените `demo` на ID вашего тенанта, который отображается в [фрагменте кода в вашем аккаунте FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Если ваш аккаунт находится в регионе ЕС, измените адрес скрипта на `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` и добавьте `region: 'eu'` в объект конфигурации.

Шаблон работает следующим образом:

- `{% extends "!theme/article.html" %}` расширяет шаблон статьи активной темы. `{{ super() }}` выводит оригинальную статью темы, а виджет размещается после неё.
- Условие `{% if %}` исключает черновики и статьи, в которых [комментарии отключены](#pelican-disable-per-article).
- `urlId` идентифицирует ветку комментариев статьи. В качестве значения используется slug статьи. См. [Slugs and Translations](#pelican-slugs-and-translations).
- `url` — это полный URL статьи, который FastComments использует для ссылок в письмах с уведомлениями и на странице модерации. Он добавляется только в том случае, если `SITEURL` является полным адресом.
- Фильтр `tojson` выводит каждое значение в виде закавыченной и экранированной JavaScript-строки, поэтому не добавляйте кавычки вокруг него.
- Класс `body` задаёт виджету ширину колонки с контентом в теме `notmyidea`.

#### Темы с другой структурой

Коду требуется, чтобы `article.html` темы определял блок с именем `content`, как это сделано во включённых темах `notmyidea` и `simple`. Если виджет не появляется, откройте `article.html` темы и используйте имя блока, содержащего статью.

Если в теме нет собственного `article.html`, Pelican использует файл из темы `simple`. В этом случае измените первую строку на `{% extends "!simple/article.html" %}`.