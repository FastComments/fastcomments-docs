ページのいいね数。いいねしたユーザーを含めることもできます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| includeUserInfo | PageReactIncludeUserInfo | いいえ |  |

## レスポンス

戻り値: [`Option[GetPageLikesAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_likes_api_response.nim)

## 例

[inline-code-attrs-start title = 'getPageLikes の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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