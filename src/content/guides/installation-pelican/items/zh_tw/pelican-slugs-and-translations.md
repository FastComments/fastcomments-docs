此範本使用文章的 slug 作為其留言串的 [urlId](/guide-customizations-and-configuration.html#url-id)。當文章的日期或分類變更，或您修改 `ARTICLE_URL` 設定時，留言串仍會與文章保持關聯。

#### 變更 Slug

預設情況下，當文章未設定 slug 時，Pelican 會根據標題產生 slug。因此變更標題會同時變更 slug，文章便會載入一個全新的空白留言串。在文章的中繼資料中設定 `Slug` 欄位，即可將 slug 固定：

[inline-code-attrs-start title = '固定 Slug 的文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

在先前的 slug 下發布的留言會保留在該 slug 之下。

#### 翻譯文章

Pelican 將具有相同 slug 但不同 `lang` 值的文章視為彼此的翻譯。由於翻譯版本共用同一個 slug，文章的所有語言版本都會顯示相同的留言串。

若要讓每種語言擁有自己的留言串，請將 `theme_overrides/article.html` 中的 `urlId` 行替換為以下內容：

[inline-code-attrs-start title = '每種語言一個留言串'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

請在網站開始收到留言之前做出此決定。之後再變更 `urlId` 格式會使文章與其現有的留言串斷開連結。

如果您將 `ARTICLE_TRANSLATION_ID` 設定為 `slug` 以外的欄位，翻譯版本可以擁有不同的 slug，且每個 slug 都有自己的留言串。