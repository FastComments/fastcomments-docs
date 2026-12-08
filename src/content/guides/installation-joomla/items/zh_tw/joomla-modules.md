此套件安裝了四種模組類型。在您進行設定之前，Joomla 不會將它們放置在任何頁面上。

| 模組 | 說明 |
|---|---|
| **FastComments - Widget** | 在任何頁面上顯示留言、即時聊天、協作聊天或圖片聊天。 |
| **FastComments - Recent Comments** | 您網站上最新的留言。 |
| **FastComments - Recent Discussions** | 最新討論活動所在的頁面。 |
| **FastComments - Top Pages** | 留言最多的頁面。 |

## 新增模組

1. 前往 `Content > Site Modules` 並點擊 `New`。
2. 選擇其中一個 `FastComments - ...` 模組。
3. 選擇一個模板位置，例如側邊欄。
4. 使用 **Menu Assignment** 和 **Access** 來選擇它顯示在哪些頁面上以及誰可以看到它。
5. 儲存。

這些模組使用外掛的 Tenant ID、地區和 SSO 設定。Recent Comments、Recent Discussions 和 Top Pages 可以設定自己的 Tenant ID，而 Recent Comments 和 Recent Discussions 可以設定顯示的項目數量（1 到 50）。Advanced 分頁包含核心模組的 Layout、Module Class 和 Caching 選項。

<div class="screenshot white-bg">
    <div class="title">側邊欄中的 Recent Comments</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="側邊欄中的 Recent Comments" />
</div>

## Widget 模組

<div class="screenshot white-bg">
    <div class="title">設定為全站即時聊天的 Widget 模組</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="設定為全站即時聊天的 Widget 模組" />
</div>

| 設定 | 說明 |
|---|---|
| **Widget** | Comments、Live Chat、Collab Chat、Collab Chat + Comments 或 Image Chat。 |
| **Thread Identifier** | 留空時，每個頁面都有自己的討論串：文章頁面使用該文章的討論串，其他頁面則使用其 URL。設定值會讓模組顯示的每個頁面共用該討論串，例如用 `site-chat` 來實現全站即時聊天。 |
| **Content Selector** | 對於 Collab Chat 和 Image Chat，這是要附加元素上的 CSS 選擇器。 |

Widget 模組可將 FastComments 放置在外掛未涵蓋的頁面上，例如聯絡頁面、分類頁面和第三方元件。在文章頁面上，它可以為該文章的討論串新增不同的 widget，例如在外掛留言旁邊顯示即時聊天。它不會重複顯示頁面上已針對相同討論串顯示的 widget，因此在外掛已顯示留言的文章頁面上，Comments 模組將不會顯示任何內容。