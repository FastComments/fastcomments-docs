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

Devuelve: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_webhooks'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
from client.rest import ApiException
from pprint import pprint

# Definir el host es opcional y por defecto es https://fastcomments.com
# Consulte configuration.py para ver la lista de todos los parámetros de configuración soportados.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# El cliente debe configurar los parámetros de autenticación y autorización
# de acuerdo con la política de seguridad del servidor de la API.
# A continuación se proporcionan ejemplos para cada método de autenticación; use el ejemplo que
# satisfaga su caso de uso de autenticación.

# Configurar la autorización mediante clave de API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Descomente lo siguiente para configurar un prefijo (por ejemplo, Bearer) para la clave de API, si es necesario
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Introduzca un contexto con una instancia del cliente de la API
with client.ApiClient(configuration) as api_client:
    # Cree una instancia de la clase de la API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (opcional)
    domain = 'domain_example' # str |  (opcional)
    source = client.WebhookSource() # WebhookSource |  (opcional)
    skip = 3.4 # float |  (opcional)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("The response of DefaultApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhooks: %s\n" % e)
[inline-code-end]