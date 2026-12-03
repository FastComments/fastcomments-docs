Poništi glas. Opcija na koju je glas dan vraća svoj zbroj.

## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Ne |  |

## Odgovor

Vraća: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Primjer

[inline-code-attrs-start title = 'deletePollVote primjer'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "Glas je uspješno izbrisan"
else:
  echo "Brisanje glasa nije uspjelo, status: ", httpResponse.status
[inline-code-end]