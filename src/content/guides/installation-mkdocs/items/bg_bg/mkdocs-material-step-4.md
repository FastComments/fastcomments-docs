Шаблонът от Стъпка 2 показва уиджета на страниците, където свойството `comments` е `true`.

#### Една страница

Добавете `comments: true` към front matter в началото на Markdown файла на страницата:

[inline-code-attrs-start title = 'Front Matter на страницата'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Всички страници в папка

Плъгинът meta прилага front matter към всяка страница в папка и нейните подпапки. Той е включен в Material for MkDocs 9.6.0 и по-нови версии. Активирайте го в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs активира плъгина `search` по подразбиране само когато настройката `plugins` липсва, затова избройте `search` изрично, за да запазите лентата за търсене.

Създайте файл с име `.meta.yml` в папката, например `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

За да изключите коментарите за една страница в папката, задайте `comments: false` в front matter на тази страница.

#### Всички страници

За да показвате коментари на всяка страница без плъгина meta, заменете първия ред на `overrides/partials/comments.html` със следното:

[inline-code-attrs-start title = 'Условие за всички страници'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Страниците, които задават `comments: false` в своя front matter, не показват уиджета. Страниците със списъци на публикации, генерирани от blog плъгина, използват шаблон, който не включва comments partial, така че уиджетът се появява в блог публикациите, но не и в списъците.

#### Преглед на сайта

Стартирайте локалния сървър с `mkdocs serve` и отворете страница, на която коментарите са активирани. Уиджетът се появява под съдържанието на страницата.

Локалният преглед и публикуваният сайт използват един и същ `urlId` за страница, така че коментарите, публикувани в прегледа, се добавят към нишката на публикуваната страница.