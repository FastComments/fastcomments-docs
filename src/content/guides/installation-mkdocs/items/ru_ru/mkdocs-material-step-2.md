Material for MkDocs включает шаблон `partials/comments.html` в конце содержимого страницы. Собственная версия этого файла в теме пуста.

Скопируйте следующий код в `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

Шаблон выводит заголовок, переведённый темой на язык сайта, и пустой контейнер. Атрибут `data-page` контейнера содержит значения для текущей страницы:

- `urlId` идентифицирует ветку комментариев страницы. Это путь страницы внутри сайта, например `/guide/install/`, или `/` для главной страницы. Страница может задать другое значение с помощью `comments_id`, как описано в разделе [Перемещение или переименование страниц](#mkdocs-moving-pages).
- `url` — это полный URL страницы, сгенерированный из `site_url`.
- `pageTitle` — это заголовок, отображаемый для страницы в инструментах модерации.

Фильтр `tojson` экранирует значения, поэтому кавычки в заголовке не сломают разметку. Сохраните одинарные кавычки вокруг значения `data-page`, так как JSON содержит двойные кавычки.

`page.url` не включает путь, заданный в `site_url`. Если вы публикуете несколько копий документации с одной и той же учётной записью FastComments, например по одной папке на версию, страницы с одинаковым путём будут иметь общую ветку комментариев. Чтобы разделить их, добавьте префикс к значению, например `"/v2/" ~ page.url`.