## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| sso | string = "" | Nee |  |

## Response

Geeft terug: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Voorbeeld

[inline-code-attrs-start title = 'deleteV1PageReact Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deleteV1PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  sso = ""
)

if response.isSome:
  echo "Page react deleted: ", response.get()
else:
  echo "Failed to delete page react: ", httpResponse.status
[inline-code-end]