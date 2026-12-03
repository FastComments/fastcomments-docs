Seneste kommentarer i præcis samme format som webhook-leveringer bruger, til at bygge integrationer (for eksempel Zapier
eksempeldata). Hver begivenhed leverer det samme kommentarobjekt, så `event` skal kun være gyldigt.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| options | const GetWebhookSamplePayloadsOptions& | Ja |  |

## Svar

Returnerer: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Eksempel

[inline-code-attrs-start title = 'getWebhookSamplePayloads Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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