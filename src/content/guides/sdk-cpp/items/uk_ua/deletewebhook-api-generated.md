Скасування підписок (REST hook unsubscribe). Тут можна видалити лише підписки, створені через цей API; вебхуки, керовані через панель керування, редагуються в панелі керування.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| id | string | Так |  |

## Відповідь

Повертає: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/APIEmptyResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад deleteWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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