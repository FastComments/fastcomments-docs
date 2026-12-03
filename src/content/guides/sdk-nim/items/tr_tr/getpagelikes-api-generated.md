Bir sayfanın beğeni sayısı, isteğe bağlı olarak beğenen kullanıcılarla birlikte.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| includeUserInfo | PageReactIncludeUserInfo | Hayır |  |

## Yanıt

Döndürür: [`Option[GetPageLikesAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_likes_api_response.nim)

## Örnek

[inline-code-attrs-start title = 'getPageLikes Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let likes = response.get()
  echo "Page likes: ", likes
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]