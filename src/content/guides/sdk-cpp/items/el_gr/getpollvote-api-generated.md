## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| id | string | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoteResponse.h)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t voteId = U("poll-vote-8f2b4c");

api->getPollVote(tenantId, voteId)
    .then([](std::shared_ptr<GetPollVoteResponse> response) {
        if (response != nullptr) {
            ucout << U("Poll vote retrieved successfully.") << std::endl;
        }
    })
    .then([](pplx::task<void> previousTask) {
        try {
            previousTask.get();
        } catch (const std::exception& e) {
            ucerr << U("Error retrieving poll vote: ") << e.what() << std::endl;
        }
    })
    .wait();
[inline-code-end]