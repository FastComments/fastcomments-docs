Pelican надає шаблонам доступ до користувацьких метаданих. Шаблон у цьому посібнику зчитує поле метаданих з іменем `comments` і не виводить віджет, якщо його значення дорівнює `false`.

У статті Markdown додайте поле до метаданих на початку файлу:

[inline-code-attrs-start title = 'Стаття Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

У статті reStructuredText використовуйте синтаксис списку полів:

[inline-code-attrs-start title = 'Стаття reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Вимкнення коментарів прибирає віджет зі статті. Наявні коментарі не видаляються, і вони з\'являться знову, якщо поле буде вилучено.

Щоб коментарі були вимкнені за замовчуванням, встановіть поле в `DEFAULT_METADATA` у `pelicanconf.py` та додайте `Comments: true` до кожної статті, яка повинна мати коментарі:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]