## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| id | string | 否 |  |
| sso | string = "" | 否 |  |

## 响应

返回：[`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## 示例

[inline-code-attrs-start title = 'deleteV2PageReact 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "react-98765",
  sso = ""
)

if response.isSome:
  let pageReact = response.get()
  echo "Page reaction removed: ", pageReact
else:
  echo "Failed to remove page reaction: ", httpResponse.status
[inline-code-end]