## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| id | string | Hayır |  |
| options | CreateV2PageReactOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[CreateV1PageReact]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_v1_page_react.nim)

## Örnek

[inline-code-attrs-start title = 'createV2PageReact Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (pageResult, httpResponse) = client.createV2PageReact(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  options = CreateV2PageReactOptions()
)

if pageResult.isSome:
  let reactPage = pageResult.get()
  echo "Sayfa tepkisi başarıyla oluşturuldu"
else:
  echo "Sayfa tepkisi oluşturulamadı: ", httpResponse.status
[inline-code-end]