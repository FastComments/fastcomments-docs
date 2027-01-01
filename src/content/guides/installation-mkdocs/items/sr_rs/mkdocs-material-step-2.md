Material for MkDocs укључује шаблон `partials/comments.html` на крају садржаја странице. Сопствена верзија ове датотеке у теми је празна.

Копирајте следећи код у `overrides/partials/comments.html`:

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

Шаблон приказује наслов, који тема преводи на језик сајта, и празан контејнер. Атрибут `data-page` контејнера садржи вредности за тренутну страницу:

- `urlId` идентификује нит коментара странице. То је путања странице у оквиру сајта, на пример `/guide/install/`, или `/` за почетну страницу. Страница може поставити другу вредност помоћу `comments_id`, као што је описано у [Померање или преименовање страница](#mkdocs-moving-pages).
- `url` је пун URL странице, генерисан из `site_url`.
- `pageTitle` је наслов приказан за страницу у алаткама за модерацију.

Филтер `tojson` избацује вредности, тако да наводници у наслову не ломе markup. Задржите једноструке наводнике око вредности `data-page`, јер JSON садржи двоструке наводнике.

`page.url` не укључује путању постављену у `site_url`. Ако објављујете више копија документације са истим FastComments налогом, на пример један директоријум по верзији, странице са истом путањом деле нит. Да бисте их раздвојили, додајте префикс вредности, на пример `"/v2/" ~ page.url`.