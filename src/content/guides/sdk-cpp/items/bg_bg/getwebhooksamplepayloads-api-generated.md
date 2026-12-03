Скорошни коментари в точно формата, който използват доставките на уебхук, за изграждане на интеграции (например примерни данни за Zapier). Всяко събитие доставя един и същ обект коментар, така че `event` само трябва да е валиден.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| options | const GetWebhookSamplePayloadsOptions& | Да |  |

## Отговор

Връща: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetWebhookSamplePayloadsResponse.h)

## Пример

[inline-code-attrs-start title = 'Пример за getWebhookSamplePayloads'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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