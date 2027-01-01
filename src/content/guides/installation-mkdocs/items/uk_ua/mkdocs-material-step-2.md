Material for MkDocs містить шаблон `partials/comments.html` у кінці вмісту сторінки. Власна версія цього файлу у темі порожня.

Скопіюйте наступний код у `overrides/partials/comments.html`:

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

Шаблон виводить заголовок, який тема перекладає мовою сайту, та порожній контейнер. Атрибут `data-page` контейнера містить значення для поточної сторінки:

- `urlId` ідентифікує гілку коментарів сторінки. Це шлях сторінки в межах сайту, наприклад `/guide/install/`, або `/` для головної сторінки. Сторінка може встановити інше значення за допомогою `comments_id`, як описано в розділі [Переміщення або перейменування сторінок](#mkdocs-moving-pages).
- `url` — це повна URL-адреса сторінки, згенерована з `site_url`.
- `pageTitle` — це заголовок, що відображається для сторінки в інструментах модерації.

Фільтр `tojson` екранує значення, тому лапки в заголовку не порушують розмітку. Зберігайте одинарні лапки навколо значення `data-page`, оскільки JSON містить подвійні лапки.

`page.url` не включає шлях, встановлений у `site_url`. Якщо ви публікуєте кілька копій документації з одним обліковим записом FastComments, наприклад по одній папці на версію, сторінки з однаковим шляхом матимуть спільну гілку. Щоб розділити їх, додайте префікс до значення, наприклад `"/v2/" ~ page.url`.