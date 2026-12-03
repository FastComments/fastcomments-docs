## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| urlId | string | Yes |  |
| id | string | No |  |
| sso | string = "" | No |  |

## Response

Returns: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## Example

[inline-code-attrs-start title = 'getV2PageReactUsers Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "Fetched page reactions users successfully"
else:
  echo "Failed to fetch page reaction users: ", httpResponse.status
[inline-code-end]
