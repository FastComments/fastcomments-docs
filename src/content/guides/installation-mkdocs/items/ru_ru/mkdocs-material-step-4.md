Шаблон из Шага 2 показывает виджет на страницах, где свойство `comments` равно `true`.

#### Одна страница

Добавьте `comments: true` в front matter в начале Markdown-файла страницы:

[inline-code-attrs-start title = 'Front Matter страницы'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Все страницы в папке

Плагин meta применяет front matter к каждой странице в папке и её подпапках. Он входит в состав Material for MkDocs 9.6.0 и более поздних версий. Включите его в `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs включает плагин `search` по умолчанию только тогда, когда настройка `plugins` отсутствует, поэтому явно укажите `search`, чтобы сохранить панель поиска.

Создайте файл с именем `.meta.yml` в папке, например `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Чтобы отключить комментарии для одной страницы в папке, установите `comments: false` в front matter этой страницы.

#### Все страницы

Чтобы показывать комментарии на каждой странице без плагина meta, замените первую строку `overrides/partials/comments.html` на следующую:

[inline-code-attrs-start title = 'Условие для всех страниц'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Страницы, у которых в front matter указано `comments: false`, не показывают виджет. Страницы со списком постов, генерируемые плагином blog, используют шаблон, который не включает partial комментариев, поэтому виджет отображается в постах блога, но не в списках.

#### Предпросмотр сайта

Запустите локальный сервер с помощью `mkdocs serve` и откройте страницу с включёнными комментариями. Виджет появится под содержимым страницы.

Локальный предпросмотр и опубликованный сайт используют один и тот же `urlId` для страницы, поэтому комментарии, оставленные в предпросмотре, добавляются в ветку опубликованной страницы.