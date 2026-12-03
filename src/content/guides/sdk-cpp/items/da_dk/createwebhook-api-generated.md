Tilmelder en URL til en comment-begivenhed (REST hook subscribe). Hvis samme URL tilmeldes samme begivenhed og domæne igen, returneres det eksisterende abonnement. Leveringer er HMAC-signeret, se webhooks-guiden; det forældede `token`-header sendes aldrig til API-abonnementer.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| createWebhookParams | CreateWebhookParams | Ja |  |

## Svar

Returnerer: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Eksempel

[inline-code-attrs-start title = 'createWebhook Eksempel'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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