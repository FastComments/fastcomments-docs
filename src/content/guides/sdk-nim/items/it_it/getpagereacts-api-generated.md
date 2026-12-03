Conteggi di reazioni personalizzati per una pagina, opzionalmente con gli utenti che hanno reagito.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| includeUserInfo | PageReactIncludeUserInfo | No |  |

## Risposta

Restituisce: [`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di getPageReacts'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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