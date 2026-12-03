Οι μεμονωμένες ψήφοι πίσω από τα αθροιστικά στοιχεία μιας ψηφοφορίας, με τις παλαιότερες πρώτες.

Μια ψηφοφορία ανήκει σε ένα σχόλιο, οπότε οι ψήφοι διαβάζονται πάντα μία ψηφοφορία τη φορά - το commentId είναι απαραίτητο. Αυτό
διατηρεί κάθε ερώτημα στα ευρετήρια που η συλλογή ήδη διαθέτει.

Τηρεί την ιδιωτικότητα της ψηφοφορίας: οι ψήφοι μιας ανώνυμης ψηφοφορίας δεν μπορούν να διαβαστούν (poll-anonymous), ούτε εδώ ούτε μέσω id.

## Παράμετροι

| Όνομα | Τύπος | Απαραίτητο | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| commentId | string | Ναι |  |
| options | const GetPollVotesOptions& | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVotesResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPollVotes'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetPollVotesOptions options;
options.limit = 25;

api->getPollVotes(U("my-tenant-123"), U("comment-a1b2c3"), options)
    .then([](std::shared_ptr<GetPollVotesResponse> response) {
        if (response && response->status == U("success")) {
            for (const auto& vote : response->votes) {
                ucout << U("Answer: ") << vote.answer << U(", Count: ") << vote.count << std::endl;
            }
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Failed to get poll votes: ") << utility::conversions::to_string_t(e.what()) << std::endl;
        }
    })
    .wait();
[inline-code-end]