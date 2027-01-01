步驟 2 的範本會在 `comments` 屬性為 `true` 的頁面上顯示小工具。

#### 單一頁面

在頁面 Markdown 檔案頂部的前置內容中加入 `comments: true`：

[inline-code-attrs-start title = '頁面前置內容'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### 資料夾中的所有頁面

meta 外掛會將前置內容套用至資料夾及其子資料夾中的每個頁面。Material for MkDocs 9.6.0 及之後的版本已內建此外掛。請在 `mkdocs.yml` 中啟用它：

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs 只有在沒有 `plugins` 設定時才會預設啟用 `search` 外掛，因此請明確列出 `search` 以保留搜尋列。

在該資料夾中建立一個名為 `.meta.yml` 的檔案，例如 `docs/guides/.meta.yml`：

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

若要關閉資料夾中某個頁面的留言功能，請在該頁面的前置內容中設定 `comments: false`。

#### 所有頁面

若要在不使用 meta 外掛的情況下於每個頁面顯示留言，請將 `overrides/partials/comments.html` 的第一行替換為以下內容：

[inline-code-attrs-start title = '所有頁面的條件'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

在前置內容中設定 `comments: false` 的頁面不會顯示小工具。由 blog 外掛產生的文章列表頁面使用的範本不包含 comments partial，因此小工具會出現在部落格文章上，而不會出現在列表頁面上。

#### 預覽網站

使用 `mkdocs serve` 啟動本機伺服器，並開啟一個已啟用留言功能的頁面。小工具會顯示在頁面內容下方。

本機預覽與已發布的網站對某個頁面使用相同的 `urlId`，因此在預覽中發布的留言會加入到已發布頁面的討論串中。