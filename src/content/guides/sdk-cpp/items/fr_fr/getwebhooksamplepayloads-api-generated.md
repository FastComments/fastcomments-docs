Commentaires récents exactement sous la forme utilisée par les livraisons de webhook, pour créer des intégrations (par exemple des données d'exemple Zapier). Chaque événement livre le même objet de commentaire, donc seul `event` doit être valide.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| options | const GetWebhookSamplePayloadsOptions& | Oui |  |

## Réponse

Retourne : [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple de getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GetWebhookSamplePayloadsOptions options;
options.webhookId = U("wh-8f2b3c9d");

api->getWebhookSamplePayloads(U("my-tenant-123"), options)
    .then([](std::shared_ptr<GetWebhookSamplePayloadsResponse> response) {
        if (response) {
            for (const auto& payload : response->payloads) {
                std::cout << payload.eventName << std::endl;
            }
        }
    })
    .wait();
[inline-code-end]