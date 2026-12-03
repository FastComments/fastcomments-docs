## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| id | string | 否 |  |
| options | CreateV2PageReactOptions | 否 |  |

## 回應

回傳：[`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## 範例

[inline-code-attrs-start title = 'createV2PageReact 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageResult, httpResponse) = client.createV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  options = CreateV2PageReactOptions()
)

if pageResult.isSome:
  let reactPage = pageResult.get()
  echo "Page reaction created successfully"
else:
  echo "Failed to create page reaction: ", httpResponse.status
[inline-code-end]