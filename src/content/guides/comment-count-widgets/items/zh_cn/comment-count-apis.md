有多个端点可以获取评论计数，具体取决于您的需求，以及您希望从浏览器、服务器还是通过 API SDK 获取。

## 公开评论计数

您可以使用上述小部件或它们所使用的 API 来获取公开评论计数。这些 API 自 2019 年以来一直保持不变，并且永远不会改变。

[inline-code-attrs-start title = '单个计数端点'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

这将返回如下结构：

[inline-code-attrs-start title = '单个计数端点响应'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` 属性始终包含在内。

[inline-code-attrs-start title = '批量计数端点'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

这将返回如下结构：

[inline-code-attrs-start title = '批量计数端点响应'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

`counts` 对象仅针对有计数的页面填充，因此如果 `counts` 中缺少某个 `urlId`，则应视为零条评论。`counts` 中的每个键都与您发送的 `urlId` 完全一致。`translations` 映射始终存在，因为它被小部件使用。

每次调用最多可请求 2,000 个 `urlIds`。超过此数量的请求将返回 `422` 状态码，错误代码为 `too-many-ids`。要获取更多页面的计数，请将它们拆分为多次调用。

批量端点是显示页面列表（例如文章索引或分类页面）计数的最佳方式。一次调用即可覆盖整个列表，无论是从浏览器还是从您的服务器发起。无需 API 密钥。

### 积分

每次调用公开计数端点会消耗一个 Small Widget Credit，而不消耗 API 积分。批量调用无论包含多少个 `urlIds`，都只消耗一个积分，因此通过一次批量调用获取 50 篇文章列表的计数只需消耗 1 个积分，而不是 50 个。

### 公开端点行为 / 缓存

公开端点具有 60 秒的缓存机制，以应对流量高峰。在内部，这是服务器上每个线程的内存中 LRU 缓存，因此当人们发表大量评论时，您可能会看到计数发生轻微变化（暂时上升然后又回落）。

公开端点始终返回*总*评论计数，而不是根评论计数。

### 服务器端 API / SDK

从您的服务器获取评论的方法是调用 [Pages API](/guide-api.html#page-structure) 并获取页面对象，其中包含总评论计数和根评论计数。我们提供的 SDK 允许您无需手动构建 API 请求即可调用此 API，并提供类型化的返回值。

`GET /api/v1/pages/by-url-id` 返回单个页面。`GET /api/v1/pages` 在一次响应中返回您账户中的所有页面，没有分页，因此在拥有大量页面的网站上，它适用于偶尔的完整同步，而不适用于渲染计数。要同时显示多个页面的计数，请使用上述批量计数端点。