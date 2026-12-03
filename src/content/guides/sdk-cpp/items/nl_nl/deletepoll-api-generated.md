Verwijder een poll van de bijbehorende comment, samen met alle uitgebrachte stemmen. De comment zelf blijft onaangetast.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| commentId | string | Ja |  |

## Response

Geeft terug: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Voorbeeld

[inline-code-attrs-start title = 'deletePoll Voorbeeld'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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