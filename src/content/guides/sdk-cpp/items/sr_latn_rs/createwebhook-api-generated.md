Pretplata URL-a na događaj komentara (REST hook subscribe). Ponovna pretplata istog URL-a na isti
događaj i domen vraća postojeću pretplatu. Isporuke su potpisane HMAC-om, vodič za webhooks;
stari `token` header se nikada ne šalje API pretplatama.

## Parametri

| Ime | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createWebhookParams | CreateWebhookParams | Da |  |

## Odgovor

Vraća: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Primer

[inline-code-attrs-start title = 'createWebhook Primer'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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