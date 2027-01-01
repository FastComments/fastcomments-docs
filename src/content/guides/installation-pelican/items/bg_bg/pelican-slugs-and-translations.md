Шаблонът използва slug на статията като [urlId](/guide-customizations-and-configuration.html#url-id) на нишката с коментари. Нишката остава свързана към статията, когато датата или категорията ѝ се променят, или когато промените настройката `ARTICLE_URL`.

#### Промяна на Slug

По подразбиране Pelican генерира slug от заглавието, когато статията не задава такъв. Промяната на заглавието тогава променя slug, а статията зарежда нова, празна нишка. Задайте полето `Slug` в метаданните на статията, за да остане slug фиксиран:

[inline-code-attrs-start title = 'Статия с фиксиран Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Коментарите, публикувани под предишен slug, се запазват под този slug.

#### Преведени статии

Pelican третира статии с еднакъв slug и различни стойности на `lang` като преводи една на друга. Тъй като преводите споделят slug, всички езикови версии на статията показват една и съща нишка с коментари.

За да дадете на всеки език собствена нишка, заменете реда `urlId` в `theme_overrides/article.html` със следното:

[inline-code-attrs-start title = 'Една нишка на език'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Направете този избор, преди сайтът да получи коментари. Промяната на формата на `urlId` по-късно прекъсва връзката между статиите и съществуващите им нишки.

Ако зададете `ARTICLE_TRANSLATION_ID` на поле, различно от `slug`, преводите могат да имат различни slug-ове, а всеки slug има собствена нишка.