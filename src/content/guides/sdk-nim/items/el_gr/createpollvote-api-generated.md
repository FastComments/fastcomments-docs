Καταγράψτε μια ψήφο σε μια δημοσκόπηση ή μετακινήστε μια υπάρχουσα σε διαφορετική επιλογή. Κάθε ψηφοφόρος έχει το πολύ μία ψήφο ανά
δημοσκόπηση, οπότε η εκ νέου κλήση για τον ίδιο ψηφοφόρο μετακινεί την ψήφο του αντί να προσθέσει νέα.

Αυτό τηρεί τις ρυθμίσεις δημοσκοπήσεων του ιστότοπου: αν η ψηφοφορία έχει οριστεί μόνο για συνδεδεμένους χρήστες, μια ψήφος μόνο με
anonUserId απορρίπτεται, και οι ανώνυμες ψήφοι υπόκεινται σε όριο ρυθμού ανά IP ανά δημοσκόπηση.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| createPollVoteBody | CreatePollVoteBody | Όχι |  |

## Απάντηση

Επιστρέφει: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Η ψήφος απέτυχε: ", httpResponse.status
[inline-code-end]