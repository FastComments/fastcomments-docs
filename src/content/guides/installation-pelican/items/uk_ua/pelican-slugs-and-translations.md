Шаблон використовує slug статті як [urlId](/guide-customizations-and-configuration.html#url-id) її гілки коментарів. Гілка залишається прив'язаною до статті, коли змінюється її дата чи категорія, або коли ви змінюєте налаштування `ARTICLE_URL`.

#### Зміна Slug

За замовчуванням Pelican генерує slug із заголовка, якщо стаття не задає власний. Тоді зміна заголовка змінює slug, і стаття завантажує нову, порожню гілку. Задайте поле `Slug` у метаданих статті, щоб зафіксувати slug:

[inline-code-attrs-start title = 'Стаття з фіксованим Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Коментарі, опубліковані під попереднім slug, залишаються під цим slug.

#### Перекладені статті

Pelican розглядає статті з однаковим slug і різними значеннями `lang` як переклади одна одної. Оскільки переклади мають спільний slug, усі мовні версії статті показують одну й ту саму гілку коментарів.

Щоб кожна мова мала власну гілку, замініть рядок `urlId` у `theme_overrides/article.html` на наступний:

[inline-code-attrs-start title = 'Одна гілка на мову'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Зробіть цей вибір до того, як сайт отримає коментарі. Пізніша зміна формату `urlId` від'єднає статті від їхніх наявних гілок.

Якщо ви задали `ARTICLE_TRANSLATION_ID` як поле, відмінне від `slug`, переклади можуть мати різні slug, і кожен slug має власну гілку.