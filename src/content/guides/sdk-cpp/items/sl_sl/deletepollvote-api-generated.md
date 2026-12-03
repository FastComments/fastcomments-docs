Umakni glas. Možnost, za katero je bil oddan, dobi svoj rezultat nazaj.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| id | string | Da |  |

## Odgovor

Vrne: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/DeletePollVoteResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer deletePollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t pollVoteId = U("vote-987654321");

api->deletePollVote(tenantId, pollVoteId)
    .then([](std::shared_ptr<DeletePollVoteResponse> response) {
        if (response->status == U("success")) {
            std::cout << U("Poll vote deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll vote") << std::endl;
        }
    })
    .wait();
[inline-code-end]