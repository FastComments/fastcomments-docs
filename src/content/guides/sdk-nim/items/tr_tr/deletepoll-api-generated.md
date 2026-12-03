Bir anketi ait olduğu yorumdan, üzerine verilmiş tüm oylarla birlikte kaldırır. Yorumun kendisine dokunulmaz.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| commentId | string | Evet |  |

## Yanıt

Döndürür: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## Örnek

[inline-code-attrs-start title = 'deletePoll Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "Anket başarıyla silindi: ", response.get()
else:
  echo "Anket silinemedi, HTTP durumu: ", httpResponse.status
[inline-code-end]