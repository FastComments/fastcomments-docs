## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| urlId | string | Tak |  |
| options | GetV1PageLikesOptions | Nie |  |

## Odpowiedź

Zwraca: [`Option[GetV1PageLikes]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v1_page_likes.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład getV1PageLikes'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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