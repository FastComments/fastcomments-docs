Webhook teslimatlarının kullandığı tam biçimde son yorumlar; entegrasyonlar oluşturmak için (örneğin Zapier
örnek verisi). Her olay aynı yorum nesnesini teslim eder, bu yüzden `event` için yalnızca geçerli olması yeterlidir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| options | const GetWebhookSamplePayloadsOptions& | Evet |  |

## Yanıt

Döndürür: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Örnek

[inline-code-attrs-start title = 'getWebhookSamplePayloads Örneği'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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