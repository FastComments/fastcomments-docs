## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| urlId | string | Sí |  |
| options | GetV2PageReactsOptions | No |  |

## Respuesta

Devuelve: [`Option[GetV2PageReacts]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_reacts.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getV2PageReacts'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV2PageReactsOptions()
)

if response.isSome:
  let pageReacts = response.get()
  echo "Page reacts fetched successfully"
else:
  echo "Failed to fetch page reacts: ", httpResponse.status
[inline-code-end]