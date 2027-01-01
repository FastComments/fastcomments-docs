Pelican чини прилагођене метаподатке доступним шаблонима. Шаблон у овом водичу чита поље метаподатака под називом `comments` и изоставља виџет када је његова вредност `false`.

У Markdown чланку, додајте поље у метаподатке на врху датотеке:

[inline-code-attrs-start title = 'Markdown чланак'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

У reStructuredText чланку, користите синтаксу листе поља:

[inline-code-attrs-start title = 'reStructuredText чланак'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Искључивање коментара уклања виџет из чланка. Постојећи коментари се не бришу, и поново се појављују ако се поље уклони.

Да бисте подразумевано оставили коментаре искључене, поставите поље у `DEFAULT_METADATA` у `pelicanconf.py`, и додајте `Comments: true` сваком чланку који треба да има коментаре:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]