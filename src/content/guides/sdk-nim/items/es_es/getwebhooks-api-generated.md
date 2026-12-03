Muestra los webhooks configurados para el tenant, tanto las filas gestionadas desde el dashboard como las suscripciones de la API.

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| options | GetWebhooksOptions | No |  |

## Respuesta

Devuelve: [`Option[GetWebhooksResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_webhooks_response.nim)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getWebhooks'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (webhooksResponse, httpResponse) = client.getWebhooks(
  tenantId = "my-tenant-123",
  options = GetWebhooksOptions()
)

if webhooksResponse.isSome:
  let webhooks = webhooksResponse.get()
  echo "Found webhooks"
else:
  echo "Failed to fetch webhooks: ", httpResponse.status
[inline-code-end]