## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| urlId | string | Sí |  |
| options | GetV1PageLikesOptions | No |  |

## Respuesta

Devuelve: [`Option[GetV1PageLikes]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v1_page_likes.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getV1PageLikes'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV1PageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV1PageLikesOptions()
)

if response.isSome:
  let pageLikes = response.get()
  echo "Page likes retrieved successfully"
else:
  echo "Failed to retrieve page likes: ", httpResponse.status
[inline-code-end]