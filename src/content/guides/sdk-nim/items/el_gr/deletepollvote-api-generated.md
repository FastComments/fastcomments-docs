Ανάκληση ψήφου. Η επιλογή στην οποία δόθηκε επανακτά το σύνολο ψήφων της.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| id | string | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[DeletePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_delete_poll_vote_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα deletePollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePollVote(
  tenantId = "my-tenant-123",
  id = "vote-abc-456"
)

if response.isSome:
  echo "Vote deleted successfully"
else:
  echo "Failed to delete vote, status: ", httpResponse.status
[inline-code-end]