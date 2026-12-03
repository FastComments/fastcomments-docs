为页面自定义反应计数，可选地包含做出反应的用户。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| includeUserInfo | PageReactIncludeUserInfo | 否 |  |

## 响应

返回：[`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## 示例

[inline-code-attrs-start title = 'getPageReacts 示例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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