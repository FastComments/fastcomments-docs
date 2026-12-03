ページのカスタムリアクション数を取得します。オプションでリアクションしたユーザーも取得できます。

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| includeUserInfo | PageReactIncludeUserInfo | いいえ |  |

## レスポンス

戻り値: [`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## 例

[inline-code-attrs-start title = 'getPageReacts の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let pageReacts = response.get()
  echo "ページのリアクションを正常に取得しました"
  echo httpResponse.status
else:
  echo "ページのリアクションの取得に失敗しました: ", httpResponse.status
[inline-code-end]