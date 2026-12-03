Abonne une URL à un événement de commentaire (abonnement REST hook). Abonner à nouveau la même URL au même
événement et domaine renvoie l'abonnement existant. Les livraisons sont signées avec HMAC, voir le
guide des webhooks ; l'en-tête hérité `token` n'est jamais envoyé aux abonnements API.

## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| createWebhookParams | CreateWebhookParams | Oui |  |

## Réponse

Renvoie : [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Exemple

[inline-code-attrs-start title = 'Exemple createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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