Sottoscrive un URL a un evento di commento (REST hook subscribe). Sottoscrivendo nuovamente lo stesso URL allo stesso
evento e dominio viene restituita la sottoscrizione esistente. Le consegne sono firmate con HMAC, consulta la
guida ai webhooks; l'header legacy `token` non viene mai inviato alle sottoscrizioni API.

## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| createWebhookParams | CreateWebhookParams | Sì |  |

## Risposta

Restituisce: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Esempio

[inline-code-attrs-start title = 'Esempio di createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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