Pelican 讓自訂中繼資料可在範本中使用。本指南中的範本會讀取名為 `comments` 的中繼資料欄位，並在其值為 `false` 時省略小工具。

在 Markdown 文章中，將該欄位加入檔案頂部的中繼資料：

[inline-code-attrs-start title = 'Markdown 文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

在 reStructuredText 文章中，使用欄位列表語法：

[inline-code-attrs-start title = 'reStructuredText 文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

關閉留言功能會將小工具從文章中移除。現有的留言不會被刪除，若移除該欄位，留言會再次顯示。

若要預設關閉留言，請在 `pelicanconf.py` 的 `DEFAULT_METADATA` 中設定該欄位，並在每篇應顯示留言的文章中加入 `Comments: true`：

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]