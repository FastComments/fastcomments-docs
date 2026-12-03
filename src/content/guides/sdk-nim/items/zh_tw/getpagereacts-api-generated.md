自訂頁面的反應計數，可選擇包含做出反應的使用者。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| includeUserInfo | PageReactIncludeUserInfo | 否 |  |

## 回應

回傳：[`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## 範例

[inline-code-attrs-start title = 'getPageReacts 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let pageReacts = response.get()
  echo "Page reacts retrieved successfully"
  echo httpResponse.status
else:
  echo "Failed to retrieve page reacts: ", httpResponse.status
[inline-code-end]