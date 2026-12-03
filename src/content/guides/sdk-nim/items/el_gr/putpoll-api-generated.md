Επισύναψη ψηφοφορίας σε σχόλιο ή ορισμός της πλήρους κατάστασης της ψηφοφορίας που ήδη διαθέτει.

Οι επιλογές αντιστοιχίζονται με βάση το id: μια επιλογή που αποστέλλεται με το id υπάρχουσας επιλογής διατηρεί τις ψήφους της (και λαμβάνει τη νέα ετικέτα και θέση), μια επιλογή που αποστέλλεται χωρίς id προστίθεται, και υπάρχουσες επιλογές που λείπουν από τη λίστα αφαιρούνται μαζί με τις ψήφους που έχουν κατατεθεί σε αυτές.

Η διατήρηση καμία υπάρχοντος id επιλογής σε ψηφοφορία που έχει ψήφους διαγράφει όλες αυτές, οπότε αυτό απαιτεί replaceVotes=true.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| commentId | string | Ναι |  |
| commentPollPutInput | CommentPollPutInput | Όχι |  |
| replaceVotes | bool | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα putPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.putPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPutInput = CommentPollPutInput(),
  replaceVotes = false
)

if response.isSome:
  let savePollResponse = response.get()
  echo "Poll saved successfully"
else:
  echo "Failed to save poll: ", httpResponse.status
[inline-code-end]