Subskrybuje URL do zdarzenia komentarza (REST hook subscribe). Ponowna subskrypcja tego samego URL do tego samego
zdarzenia i domeny zwraca istniejącą subskrypcję. Dostarczenia są podpisywane HMAC, zobacz przewodnik
webhooks; starszy nagłówek `token` nigdy nie jest wysyłany do subskrypcji API.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| createWebhookParams | CreateWebhookParams | Tak |  |

## Odpowiedź

Zwraca: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Przykład

[inline-code-attrs-start title = 'Przykład createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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