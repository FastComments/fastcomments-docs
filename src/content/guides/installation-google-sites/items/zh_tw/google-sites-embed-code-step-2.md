將以下程式碼貼入嵌入程式碼框，然後點擊 **Next** 與 **Insert**。

[code-example-start config = {url: 'https://sites.google.com/view/your-site/about', urlId: 'about-page'}; linesToHighlight = [6, 7]; title = 'Google Sites FastComments 程式碼'; code-example-end]

在每個頁面上修改這兩個反白顯示的值：

- `urlId` 用於識別留言串。在每個頁面上使用不同的值，例如 `'about-page'` 或 `'contact-page'`。使用相同 `urlId` 的頁面會顯示相同的留言串。
- `url` 是該頁面的公開網址。它用於指向該頁面的連結，例如在通知電子郵件中。

Google Sites 在由 Google 網域提供的獨立框架中執行嵌入程式碼，而不是在您網站的頁面網址上。若沒有 `urlId`，小工具會使用該框架的網址，而此網址在每次頁面載入時都會改變，因此將無法再次找到該留言串。請在每個嵌入中設定 `urlId`。