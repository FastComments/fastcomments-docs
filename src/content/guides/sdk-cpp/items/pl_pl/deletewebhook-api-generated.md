Anulowanie subskrypcji (REST hook unsubscribe). Tutaj można usuwać tylko subskrypcje utworzone za pomocą tego API; webhooki zarządzane z poziomu dashboardu są edytowane w dashboardzie.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| id | string | Tak |  |

## Odpowiedź

Zwraca: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład deleteWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
void deleteWebhookExample()
{
    utility::string_t tenantId = U("my-tenant-123");
    utility::string_t webhookId = U("webhook-abc-789");

    api->deleteWebhook(tenantId, webhookId)
        .then([](std::shared_ptr<APIEmptyResponse> response) {
            if (response) {
                std::cout << "Webhook deleted successfully" << std::endl;
            }
        })
        .then([](pplx::task<std::shared_ptr<APIEmptyResponse>> previousTask) {
            try {
                previousTask.get();
            } catch (const std::exception& e) {
                std::cerr << "Failed to delete webhook: " << e.what() << std::endl;
            }
        })
        .wait();
}
[inline-code-end]