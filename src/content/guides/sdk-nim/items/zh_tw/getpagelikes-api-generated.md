頁面的按讚數，可選擇包含按讚的使用者。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| includeUserInfo | PageReactIncludeUserInfo | 否 |  |

## 回應

回傳：[`Option[GetPageLikesAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_likes_api_response.nim)

## 範例

[inline-code-attrs-start title = 'getPageLikes 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let likes = response.get()
  echo "Page likes: ", likes
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]