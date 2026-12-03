Kullanımda olan kimlik bilgisini tanımlar: ait olduğu kiracıyı (tenant) ve OAuth token'ları için onu yetkilendiren kullanıcıyı belirtir.
Entegrasyonlar bunu bir bağlantıyı test etmek ve etiketlemek için kullanır.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |

## Yanıt

Döndürür: [`Option[GetMeResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_me_response.nim)

## Örnek

[inline-code-attrs-start title = 'getMe Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getMe(
  tenantId = "my-tenant-123"
)

if response.isSome:
  let me = response.get()
  echo "Current user: ", me
else:
  echo "Failed to fetch user info: ", httpResponse.status
[inline-code-end]