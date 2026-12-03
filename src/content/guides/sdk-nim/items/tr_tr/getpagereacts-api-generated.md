Bir sayfa için özel tepki sayıları, isteğe bağlı olarak tepki veren kullanıcılarla birlikte.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| includeUserInfo | PageReactIncludeUserInfo | Hayır |  |

## Yanıt

Döndürür: [`Option[GetPageReactsAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_reacts_api_response.nim)

## Örnek

[inline-code-attrs-start title = 'getPageReacts Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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