留言串以 Wagtail 頁面 ID 識別，因此留言串會跟隨頁面記錄。

- 移動頁面或更改其 slug 時，ID 保持不變。頁面會保留其留言。
- 複製頁面會建立一個具有新 ID 的新頁面。副本一開始是空的留言串，而原始頁面會保留其留言。
- 頁面的別名是一個具有自己 ID 的獨立頁面。它有自己的留言串。

#### 已翻譯的頁面

在 Wagtail 中，頁面的每個翻譯版本都是一個具有自己 ID 的獨立頁面。因此，預設情況下每個翻譯版本都有自己的留言串。

同一頁面的各個翻譯版本共用相同的 `translation_key` 值（一個 UUID）。Wagtail 的 `simple_translation` 模組在將頁面複製到另一種語言時會保留此值。若要在頁面的所有翻譯版本上顯示同一個留言串，請在 `includes/fastcomments.html` 中使用翻譯鍵作為 `urlId`：

[inline-code-attrs-start title = '所有翻譯版本共用一個留言串'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

當頁面在頁面管理器中被複製時，Wagtail 會為其指定一個新的 `translation_key`，因此副本仍然會有自己的留言串。

請在網站還沒有留言之前就選定此值。在已上線的網站上更改 `urlId` 會使每個頁面載入不同的留言串，而現有留言串中的留言將不再顯示。