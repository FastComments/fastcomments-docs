Naroči URL na dogodek komentarja (REST hook subscribe). Ponovna naročnina istega URL-ja na isti
dogodek in domeno vrne obstoječo naročnino. Dostave so podpisane s HMAC, glejte vodnik za
webhooks; zastarela glava `token` nikoli ni poslana naročninam API.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenantId | string | Da |  |
| createWebhookParams | CreateWebhookParams | Da |  |

## Odgovor

Vrne: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Primer

[inline-code-attrs-start title = 'Primer createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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