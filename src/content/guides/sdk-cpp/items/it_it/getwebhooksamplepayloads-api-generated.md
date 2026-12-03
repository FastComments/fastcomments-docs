Commenti recenti esattamente nel formato utilizzato dalle consegne dei webhook, per creare integrazioni (ad esempio dati di esempio per
Zapier). Ogni evento consegna lo stesso oggetto commento, quindi `event` deve solo essere valido.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| options | const GetWebhookSamplePayloadsOptions& | Sì |  |

## Risposta

Restituisce: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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