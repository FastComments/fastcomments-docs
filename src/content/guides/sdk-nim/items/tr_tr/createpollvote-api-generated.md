Bir ankette oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin anket başına en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine mevcut oyunu taşır.

Bu, sitenin anket ayarlarına uyar: oylama yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca anonim bir anonUserId ile yapılan oy reddedilir ve anonim oylar IP başına anket başına hız sınırına tabidir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| createPollVoteBody | CreatePollVoteBody | Hayır |  |

## Yanıt

Döndürür: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Örnek

[inline-code-attrs-start title = 'createPollVote Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Oy verilemedi: ", httpResponse.status
[inline-code-end]