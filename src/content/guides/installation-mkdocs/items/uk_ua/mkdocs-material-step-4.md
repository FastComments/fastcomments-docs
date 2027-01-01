Шаблон із Кроку 2 показує віджет на сторінках, де властивість `comments` має значення `true`.

#### Одна сторінка

Додайте `comments: true` до front matter на початку Markdown-файлу сторінки:

[inline-code-attrs-start title = 'Front Matter сторінки'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Усі сторінки в папці

Плагін meta застосовує front matter до кожної сторінки в папці та її підпапках. Він входить до складу Material for MkDocs 9.6.0 і пізніших версій. Увімкніть його в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs вмикає плагін `search` за замовчуванням лише тоді, коли налаштування `plugins` відсутнє, тому явно вкажіть `search`, щоб зберегти панель пошуку.

Створіть файл із назвою `.meta.yml` у папці, наприклад `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Щоб вимкнути коментарі для однієї сторінки в папці, встановіть `comments: false` у front matter цієї сторінки.

#### Усі сторінки

Щоб показувати коментарі на кожній сторінці без плагіна meta, замініть перший рядок `overrides/partials/comments.html` на наступний:

[inline-code-attrs-start title = 'Умова для всіх сторінок'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Сторінки, які встановлюють `comments: false` у своєму front matter, не показують віджет. Сторінки списку публікацій, що генеруються плагіном blog, використовують шаблон, який не включає partial коментарів, тому віджет з'являється на публікаціях блогу, але не на списках.

#### Попередній перегляд сайту

Запустіть локальний сервер за допомогою `mkdocs serve` і відкрийте сторінку, на якій увімкнено коментарі. Віджет з'являється під вмістом сторінки.

Локальний попередній перегляд і опублікований сайт використовують однаковий `urlId` для сторінки, тому коментарі, додані в попередньому перегляді, додаються до гілки опублікованої сторінки.