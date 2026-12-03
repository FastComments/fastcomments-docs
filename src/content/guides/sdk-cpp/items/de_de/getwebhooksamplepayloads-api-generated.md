Neueste Kommentare in exakt der Form, wie Webhook-Zustellungen sie verwenden, zum Aufbau von Integrationen (z. B. Zapier-Beispieldaten). Jedes Event liefert dasselbe Kommentarobjekt, daher muss `event` nur gültig sein.

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | const GetWebhookSamplePayloadsOptions& | Ja |  |

## Antwort

Gibt zurück: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Beispiel

[inline-code-attrs-start title = 'getWebhookSamplePayloads Beispiel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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