## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| id | string | Nee |  |
| sso | string = "" | Nee |  |

## Response

Geeft terug: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'getV2PageReactUsers Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "Paginareactie-gebruikers succesvol opgehaald"
else:
  echo "Ophalen van paginareactie-gebruikers mislukt: ", httpResponse.status
[inline-code-end]