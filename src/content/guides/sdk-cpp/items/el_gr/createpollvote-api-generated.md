Καταγράφει μια ψήφο σε μια δημοσκόπηση, ή μετακινεί μια υπάρχουσα ψήφο σε διαφορετική επιλογή. Κάθε ψηφοφόρος έχει το πολύ μία ψήφο ανά
δημοσκόπηση, οπότε η επίκληση αυτής ξανά για τον ίδιο ψηφοφόρο μετακινεί την ψήφο του αντί να προσθέσει νέα.

Αυτό τηρεί τις ρυθμίσεις δημοσκοπήσεων του ιστότοπου: αν η ψηφοφορία έχει οριστεί μόνο για συνδεδεμένους χρήστες, μια ψήφος με μόνο
anonUserId απορρίπτεται, και οι ανώνυμες ψήφοι υπόκεινται σε περιορισμό ρυθμού ανά IP ανά δημοσκόπηση.

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| createPollVoteBody | CreatePollVoteBody | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]