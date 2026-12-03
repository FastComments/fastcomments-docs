Hangi seçeneğe kimin oy verdiği. Anonim anketler asla yanıt vermez, yalnızca yöneticilere açık anketler yalnızca bir yönetici veya moderatör için yanıt verir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| commentId | string | Evet |  |
| options | GetPollVotersOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Örnek

[inline-code-attrs-start title = 'getPollVoters Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Anket oyları başarıyla alındı"
else:
  echo "Anket oyları alınamadı: ", httpResponse.status
[inline-code-end]