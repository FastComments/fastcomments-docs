Nedavni komentarji v točno takšni obliki, kot jo uporabljajo dostave webhookov, namenjeni izgradnji integracij (na primer vzorčni podatki za
Zapier). Vsak dogodek dostavi isti objekt komentarja, zato mora biti le `event` veljaven.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| options | const GetWebhookSamplePayloadsOptions& | Da |  |

## Odgovor

Vrne: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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