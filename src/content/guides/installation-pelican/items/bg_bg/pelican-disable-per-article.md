Pelican предоставя персонализирани метаданни на шаблоните. Шаблонът в това ръководство чете метаданно поле с име `comments` и пропуска уиджета, когато стойността му е `false`.

В Markdown статия добавете полето към метаданните в началото на файла:

[inline-code-attrs-start title = 'Markdown статия'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

В статия на reStructuredText използвайте синтаксиса на списъка с полета:

[inline-code-attrs-start title = 'reStructuredText статия'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Изключването на коментарите премахва уиджета от статията. Съществуващите коментари не се изтриват и се появяват отново, ако полето бъде премахнато.

За да оставите коментарите изключени по подразбиране, задайте полето в `DEFAULT_METADATA` в `pelicanconf.py` и добавете `Comments: true` към всяка статия, която трябва да има коментари:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]