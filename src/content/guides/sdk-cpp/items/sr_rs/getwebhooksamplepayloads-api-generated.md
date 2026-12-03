Недавни коментари у тачно истом облику који користе webhook доставе, за израду интеграција (на пример Zapier
пример података). Сваки догађај доставља исти објекат коментара, тако да `event` само мора бити валидан.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| options | const GetWebhookSamplePayloadsOptions& | Да |  |

## Одговор

Враћа: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Пример

[inline-code-attrs-start title = 'getWebhookSamplePayloads пример'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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