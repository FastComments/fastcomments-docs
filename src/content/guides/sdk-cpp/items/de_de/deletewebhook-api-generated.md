Abmeldungen (REST-Hook-Abmeldung). Nur über diese API erstellte Abonnements können hier gelöscht werden; im Dashboard verwaltete Webhooks werden im Dashboard bearbeitet.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| id | string | Ja |  |

## Antwort

Gibt zurück: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Beispiel

[inline-code-attrs-start title = 'deleteWebhook Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
void deleteWebhookExample()
{
    utility::string_t tenantId = U("my-tenant-123");
    utility::string_t webhookId = U("webhook-abc-789");

    api->deleteWebhook(tenantId, webhookId)
        .then([](std::shared_ptr<APIEmptyResponse> response) {
            if (response) {
                std::cout << "Webhook erfolgreich gelöscht" << std::endl;
            }
        })
        .then([](pplx::task<std::shared_ptr<APIEmptyResponse>> previousTask) {
            try {
                previousTask.get();
            } catch (const std::exception& e) {
                std::cerr << "Fehler beim Löschen des Webhooks: " << e.what() << std::endl;
            }
        })
        .wait();
}
[inline-code-end]