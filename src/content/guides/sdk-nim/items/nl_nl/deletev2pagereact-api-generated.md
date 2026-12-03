## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| id | string | Nee |  |
| sso | string = "" | Nee |  |

## Response

Geeft terug: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Voorbeeld

[inline-code-attrs-start title = 'deleteV2PageReact Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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