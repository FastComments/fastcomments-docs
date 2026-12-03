Прилажује URL догађају коментара (REST hook subscribe). Понављање пријаве истог URL-а за исти
догађај и домен враћа постојећу пријаву. Испоруке су потписане HMAC-ом, погледајте водич за
webhooks; застарели `token` заглавље се никада не шаље API пријавама.

## Параметри

| Назив | Тип | Обавезно | Опис |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| createWebhookParams | CreateWebhookParams | Да |  |

## Одговор

Враћа: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Пример

[inline-code-attrs-start title = 'createWebhook пример'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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