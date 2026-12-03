Retirer un vote. L'option sur laquelle il a été voté récupère son décompte.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| id | string | Oui |  |

## Réponse

Retourne : [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/DeletePollVoteResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple deletePollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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