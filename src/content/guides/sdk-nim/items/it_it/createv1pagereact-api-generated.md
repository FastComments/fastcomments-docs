## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| urlId | string | Sì |  |
| options | CreateV1PageReactOptions | No |  |

## Risposta

Restituisce: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Esempio

[inline-code-attrs-start title = 'Esempio di createV1PageReact'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageReactResult, httpResponse) = client.createV1PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = CreateV1PageReactOptions()
)

if pageReactResult.isSome:
  let pageReact = pageReactResult.get()
  echo "Page react created successfully"
else:
  echo "Failed to create page react: ", httpResponse.status
[inline-code-end]