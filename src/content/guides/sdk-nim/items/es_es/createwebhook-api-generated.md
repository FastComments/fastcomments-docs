Suscribe una URL a un evento de comentario (suscripción de REST hook). Suscribir la misma URL al mismo
evento y dominio de nuevo devuelve la suscripción existente. Las entregas están firmadas con HMAC, consulte la
guía de webhooks; el encabezado heredado `token` nunca se envía a las suscripciones de la API.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| createWebhookParams | CreateWebhookParams | No |  |

## Respuesta

Devuelve: [`Option[CreateWebhookResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_webhook_response.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de createWebhook'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhookResponse, httpResponse) = client.createWebhook(
  tenantId = "my-tenant-123",
  createWebhookParams = CreateWebhookParams(
    url = "https://example.com/hooks/fastcomments",
    events = @["comment.created", "comment.approved"],
    isActive = true
  )
)

if webhookResponse.isSome:
  echo "Webhook creado correctamente"
else:
  echo "Error al crear el webhook"
[inline-code-end]