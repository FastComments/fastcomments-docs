## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| commentId | string | Da |  |

## Odgovor

Vraća: [`Option[GetPollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_response.nim)

## Primjer

[inline-code-attrs-start title = 'getPoll primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-4f8a2b1c9d"
)

if response.isSome:
  let poll = response.get()
  echo "Anketa uspješno dohvaćena: ", poll.pollId
else:
  echo "Anketa nije pronađena. HTTP status: ", httpResponse.status
[inline-code-end]