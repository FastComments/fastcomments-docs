Das Template verwendet den Slug des Artikels als [urlId](/guide-customizations-and-configuration.html#url-id) seines Kommentar-Threads. Der Thread bleibt mit dem Artikel verbunden, wenn sich sein Datum oder seine Kategorie ändert oder wenn Sie die Einstellung `ARTICLE_URL` ändern.

#### Ändern eines Slugs

Standardmäßig erzeugt Pelican den Slug aus dem Titel, wenn ein Artikel keinen setzt. Eine Änderung des Titels ändert dann auch den Slug, und der Artikel lädt einen neuen, leeren Thread. Setzen Sie das Feld `Slug` in den Metadaten des Artikels, um den Slug festzuhalten:

[inline-code-attrs-start title = 'Artikel mit festem Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Kommentare, die unter einem früheren Slug gepostet wurden, bleiben unter diesem Slug erhalten.

#### Übersetzte Artikel

Pelican behandelt Artikel mit demselben Slug und unterschiedlichen `lang`-Werten als Übersetzungen voneinander. Da sich Übersetzungen einen Slug teilen, zeigen alle Sprachversionen eines Artikels denselben Kommentar-Thread.

Um jeder Sprache einen eigenen Thread zu geben, ersetzen Sie die Zeile `urlId` in `theme_overrides/article.html` durch Folgendes:

[inline-code-attrs-start title = 'Ein Thread pro Sprache'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Treffen Sie diese Entscheidung, bevor die Website Kommentare erhält. Eine spätere Änderung des `urlId`-Formats trennt Artikel von ihren bestehenden Threads.

Wenn Sie `ARTICLE_TRANSLATION_ID` auf ein anderes Feld als `slug` setzen, können Übersetzungen unterschiedliche Slugs haben, und jeder Slug hat seinen eigenen Thread.