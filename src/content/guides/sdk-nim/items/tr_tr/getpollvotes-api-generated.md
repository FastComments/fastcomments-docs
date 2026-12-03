Bir anketin toplamlarının ardındaki bireysel oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek seferde bir anket için okunur - commentId zorunludur. Bu, koleksiyonun zaten sahip olduğu indeksler üzerindeki her sorguyu tutar.

Anketin gizliliğine uyar: anonim bir anketin oyları okunamaz (poll-anonymous), burada veya id ile.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| commentId | string | Evet |  |
| options | GetPollVotesOptions | Hayır |  |

## Yanıt

Döndürür: [`Option[GetPollVotesResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_votes_response.nim)

## Örnek

[inline-code-attrs-start title = 'getPollVotes Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVotes(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotesOptions()
)

if response.isSome:
  let pollVotes = response.get()
  echo "Found ", pollVotes.votes.len, " votes"
else:
  echo "Failed to fetch poll votes: ", httpResponse.status
[inline-code-end]