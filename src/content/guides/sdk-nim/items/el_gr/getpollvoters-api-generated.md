Ποιος ψήφισε για ποια επιλογή. Τα ανώνυμα ψηφοφορίες δεν απαντούν ποτέ, οι ψηφοφορίες μόνο για διαχειριστές απαντούν μόνο για διαχειριστή ή συντονιστή.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| commentId | string | Ναι |  |
| options | GetPollVotersOptions | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPollVoters'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Poll voters retrieved successfully"
else:
  echo "Failed to retrieve poll voters: ", httpResponse.status
[inline-code-end]