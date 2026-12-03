## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| commentId | string | Ναι |  |

## Απάντηση

Επιστρέφει: [`Option[GetPollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-4f8a2b1c9d"
)

if response.isSome:
  let poll = response.get()
  echo "Poll retrieved successfully: ", poll.pollId
else:
  echo "Poll not found. HTTP status: ", httpResponse.status
[inline-code-end]