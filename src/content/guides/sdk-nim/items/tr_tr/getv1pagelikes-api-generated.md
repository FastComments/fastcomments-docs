## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| options | GetV1PageLikesOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[GetV1PageLikes]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v1_page_likes.nim)

## Örnek

[inline-code-attrs-start title = 'getV1PageLikes Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV1PageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV1PageLikesOptions()
)

if response.isSome:
  let pageLikes = response.get()
  echo "Sayfa beğenileri başarıyla alındı"
else:
  echo "Sayfa beğenileri alınamadı: ", httpResponse.status
[inline-code-end]