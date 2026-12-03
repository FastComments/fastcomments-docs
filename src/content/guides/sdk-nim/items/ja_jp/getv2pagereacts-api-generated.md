## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| urlId | string | はい |  |
| options | GetV2PageReactsOptions | いいえ |  |

## レスポンス

戻り値: [`Option[GetV2PageReacts]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_reacts.nim)

## 例

[inline-code-attrs-start title = 'getV2PageReacts の例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV2PageReactsOptions()
)

if response.isSome:
  let pageReacts = response.get()
  echo "Page reacts fetched successfully"
else:
  echo "Failed to fetch page reacts: ", httpResponse.status
[inline-code-end]