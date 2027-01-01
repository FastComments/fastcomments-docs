В шаблоне в качестве [urlId](/guide-customizations-and-configuration.html#url-id) ветки комментариев используется slug статьи. Ветка остаётся привязанной к статье при изменении её даты или категории, а также при изменении настройки `ARTICLE_URL`.

#### Изменение slug

По умолчанию Pelican генерирует slug из заголовка, если статья не задаёт его явно. Тогда изменение заголовка меняет slug, и статья загружает новую пустую ветку. Задайте поле `Slug` в метаданных статьи, чтобы зафиксировать slug:

[inline-code-attrs-start title = 'Статья с фиксированным slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Комментарии, оставленные под прежним slug, сохраняются под этим slug.

#### Переведённые статьи

Pelican считает статьи с одинаковым slug и разными значениями `lang` переводами друг друга. Поскольку переводы используют один slug, все языковые версии статьи показывают одну и ту же ветку комментариев.

Чтобы у каждого языка была своя ветка, замените строку `urlId` в `theme_overrides/article.html` на следующую:

[inline-code-attrs-start title = 'Одна ветка на язык'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Примите это решение до того, как сайт получит комментарии. Изменение формата `urlId` позже отключит статьи от их существующих веток.

Если вы зададите `ARTICLE_TRANSLATION_ID` равным полю, отличному от `slug`, переводы могут иметь разные slug, и у каждого slug будет своя ветка.