## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| urlId | string | Oui |  |
| options | CreateV1PageReactOptions | Non |  |

## Réponse

Retourne : [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Exemple

[inline-code-attrs-start title = 'Exemple de createV1PageReact'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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