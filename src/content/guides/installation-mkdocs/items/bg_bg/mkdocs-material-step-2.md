Material for MkDocs включва шаблона `partials/comments.html` в края на съдържанието на страницата. Собствената версия на този файл в темата е празна.

Копирайте следния код в `overrides/partials/comments.html`:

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

Шаблонът извежда заглавие, преведено от темата на езика на сайта, и празен контейнер. Атрибутът `data-page` на контейнера съдържа стойностите за текущата страница:

- `urlId` идентифицира нишката с коментари на страницата. Това е пътят на страницата в рамките на сайта, например `/guide/install/`, или `/` за началната страница. Страница може да зададе различна стойност чрез `comments_id`, както е описано в [Преместване или преименуване на страници](#mkdocs-moving-pages).
- `url` е пълният URL на страницата, генериран от `site_url`.
- `pageTitle` е заглавието, показвано за страницата в инструментите за модерация.

Филтърът `tojson` екранира стойностите, така че кавички в заглавие не нарушават маркирането. Запазете единичните кавички около стойността на `data-page`, защото JSON съдържа двойни кавички.

`page.url` не включва пътя, зададен в `site_url`. Ако публикувате няколко копия на документацията с една и съща FastComments регистрация, например по една папка за всяка версия, страници с еднакъв път споделят нишка. За да ги разделите, добавете префикс към стойността, например `"/v2/" ~ page.url`.