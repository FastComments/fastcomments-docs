## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Antwort

Gibt zurück: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetPollVoteResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getPollVote Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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