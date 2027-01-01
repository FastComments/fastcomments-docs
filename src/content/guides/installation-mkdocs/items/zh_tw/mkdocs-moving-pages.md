頁面的留言串由其 [urlId](/guide-customizations-and-configuration.html#url-id) 識別，本指南中的範本會從頁面的路徑產生此識別碼。更改頁面的標題或網站的網域不會影響其留言串。

當您重新命名或移動 Markdown 檔案，或更改 `use_directory_urls` 設定時，路徑會改變。此時頁面會載入一個新的空白留言串。現有的留言會保留在先前的路徑之下。

若要在移動頁面時保留留言串，請在移動後頁面的 front matter 中將 `comments_id` 設定為其先前的路徑：

[inline-code-attrs-start title = '移動後頁面的 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

該值必須與先前的 `urlId` 完全一致，包括開頭和結尾的斜線。對於由 `docs/guide/install.md` 產生的頁面，該值為 `/guide/install/`。如果 `use_directory_urls` 為 `false`，則該值為 `/guide/install.html`。

`comments_id` 是由本指南中的範本定義的屬性，並非 MkDocs 的設定。具有相同 `comments_id` 的兩個頁面會顯示相同的留言串。