Supprime un sondage de son commentaire, ainsi que tous les votes qui y ont été exprimés. Le commentaire lui-même reste inchangé.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| commentId | string | Oui |  |

## Réponse

Retourne : [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple de deletePoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-9f8e7d6c");

api->deletePoll(tenantId, commentId)
    .then([](std::shared_ptr<APIEmptyResponse> response) {
        if (response) {
            std::cout << U("Poll deleted successfully") << std::endl;
        } else {
            std::cout << U("Failed to delete poll") << std::endl;
        }
    })
    .wait();
[inline-code-end]