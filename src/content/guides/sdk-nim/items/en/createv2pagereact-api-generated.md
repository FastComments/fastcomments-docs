## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| urlId | string | Yes |  |
| id | string | No |  |
| options | CreateV2PageReactOptions | No |  |

## Response

Returns: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Example

[inline-code-attrs-start title = 'createV2PageReact Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
