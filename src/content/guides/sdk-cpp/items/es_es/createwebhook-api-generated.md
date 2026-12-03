Suscribe una URL a un evento de comentario (suscripción de REST hook). Suscribir la misma URL al mismo
evento y dominio de nuevo devuelve la suscripción existente. Las entregas están firmadas con HMAC, consulte la
guía de webhooks; el encabezado heredado `token` nunca se envía a las suscripciones de la API.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| createWebhookParams | CreateWebhookParams | Sí |  |

## Respuesta

Devuelve: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createWebhook'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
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