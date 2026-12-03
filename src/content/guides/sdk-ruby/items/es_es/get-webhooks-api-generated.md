Lista los webhooks configurados para el tenant, tanto las filas gestionadas desde el dashboard como las suscripciones de la API.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí |  |
| event | string | query | No |  |
| domain | string | query | No |  |
| source | string | query | No |  |
| skip | number | query | No |  |

## Respuesta

Devuelve: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhooks_response.rb)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_webhooks'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configurar autorización
FastCommentsClient.configure do |config|
  # Configurar autorización de clave API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Descomenta la siguiente línea para establecer un prefijo para la clave API, p. ej. 'Bearer' (por defecto es nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  domain: 'domain_example', # String | 
  source: FastCommentsClient::WebhookSource::DASHBOARD, # WebhookSource | 
  skip: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhooks(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhooks: #{e}"
end
[inline-code-end]