取得計數的方式有幾個端點，取決於您的需求，以及您想從瀏覽器、伺服器或使用 API SDK 來取得。

## 公開留言計數

您可以使用上述的小工具或它們所使用的 API 來取得公開留言計數。這些 API 自 2019 年以來一直沒有改變，並且永遠不會改變。

[inline-code-attrs-start title = '單一計數端點'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

這將回傳如下結構：

[inline-code-attrs-start title = '單一計數端點回應'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` 屬性始終會被包含。

[inline-code-attrs-start title = '批次計數端點'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

這將回傳如下結構：

[inline-code-attrs-start title = '批次計數端點回應'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

`counts` 物件只會為有計數的頁面填入資料，因此如果 `counts` 中缺少某個 `urlId`，請將其視為零則留言。`counts` 中的每個鍵值都與您發送的 `urlId` 完全一致。`translations` 映射始終存在，因為它是供小工具使用的。

每次呼叫最多可請求 2,000 個 `urlIds`。超過此數量的請求會回傳 `422` 錯誤碼 `too-many-ids`。若要取得更多頁面的計數，請將它們拆分為多次呼叫。

批次端點是顯示頁面清單（例如文章索引或分類頁面）計數的最佳方式。一次呼叫即可涵蓋整個清單，無論是從瀏覽器還是從您的伺服器發起。不需要 API 金鑰。

### 點數

每次呼叫公開計數端點會使用一個 Small Widget Credit，而不會使用 API 點數。批次呼叫無論包含多少個 `urlIds`，都只使用一個點數，因此透過一次批次呼叫取得 50 篇文章清單的計數，成本為 1 個點數，而不是 50 個。

### 公開端點行為 / 快取

公開端點具有 60 秒的快取機制，以應對流量高峰。在內部，這是伺服器上每執行緒的記憶體內 LRU 快取，因此當人們大量留言時，您可能會看到計數略有變化（先上升然後暫時回落）。

公開端點始終回傳*總*留言數，而不是根留言數。

### 伺服器端 API / SDK

從您的伺服器取得留言的方式是呼叫 [Pages API](/guide-api.html#page-structure) 並取得頁面物件，其中包含總留言數和根留言數。我們提供的 SDK 讓您無需手動建構 API 請求即可呼叫此 API，並提供帶有型別的回傳值。

`GET /api/v1/pages/by-url-id` 回傳單一頁面。`GET /api/v1/pages` 在一次回應中回傳您帳戶上的每個頁面，沒有分頁，因此在擁有大量頁面的網站上，它適用於偶爾的完整同步，而不是用於渲染計數。若要一次顯示多個頁面的計數，請使用上述的批次計數端點。