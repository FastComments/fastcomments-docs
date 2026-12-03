Підписує URL на подію коментаря (REST hook subscribe). Повторна підписка того самого URL на ту саму подію та домен повертає наявну підписку. Доставки підписуються HMAC, див. посібник із webhooks; застарілий заголовок `token` ніколи не надсилається до API-підписок.

## Параметри

| Назва | Тип | Обов'язково | Опис |
|------|------|----------|-------------|
| tenantId | string | Так |  |
| createWebhookParams | CreateWebhookParams | Так |  |

## Відповідь

Повертає: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Приклад

[inline-code-attrs-start title = 'Приклад createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreateWebhookParams params;
params.url = utility::string_t(U("https://mysite.com/api/fastcomments-webhook"));
params.event = utility::string_t(U("new-comment"));

api->createWebhook(utility::string_t(U("my-tenant-123")), params)
    .then([](std::shared_ptr<CreateWebhookResponse> response) {
        if (response) {
            utility::cout_t << U("Webhook created: ")
                            << response->id << std::endl;
        }
    })
    .wait();
[inline-code-end]