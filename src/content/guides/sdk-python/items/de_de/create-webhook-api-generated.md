Abonniert eine URL für ein Kommentar-Ereignis (REST-Hook-Subscribe). Wird dieselbe URL erneut für dasselbe
Ereignis und dieselbe Domain abonniert, wird das bestehende Abonnement zurückgegeben. Zustellungen sind HMAC-signiert, siehe
Webhooks-Leitfaden; der Legacy-`token`-Header wird niemals an API-Abonnements gesendet.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Antwort

Gibt zurück: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_webhook_response.py)

## Beispiel

[inline-code-attrs-start title = 'create_webhook Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_webhook_params import CreateWebhookParams
from client.models.create_webhook_response import CreateWebhookResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    create_webhook_params = client.CreateWebhookParams() # CreateWebhookParams | 

    try:
        api_response = api_instance.create_webhook(tenant_id, create_webhook_params)
        print("The response of DefaultApi->create_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_webhook: %s\n" % e)
[inline-code-end]