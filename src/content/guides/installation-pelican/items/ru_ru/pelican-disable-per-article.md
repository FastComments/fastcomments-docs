Pelican делает пользовательские метаданные доступными для шаблонов. Шаблон из этого руководства читает поле метаданных с именем `comments` и не выводит виджет, если его значение равно `false`.

В статье Markdown добавьте поле в метаданные в начале файла:

[inline-code-attrs-start title = 'Статья Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

В статье reStructuredText используйте синтаксис списка полей:

[inline-code-attrs-start title = 'Статья reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Отключение комментариев удаляет виджет из статьи. Существующие комментарии не удаляются и появляются снова, если поле убрать.

Чтобы комментарии были отключены по умолчанию, задайте поле в `DEFAULT_METADATA` в `pelicanconf.py` и добавьте `Comments: true` в каждую статью, где комментарии должны быть включены:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]