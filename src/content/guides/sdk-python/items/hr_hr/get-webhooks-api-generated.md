Navodi webhooks konfigurirane za tenant, uključujući retke upravljane putem dashboarda i API pretplate.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| domain | string | query | Ne |  |
| source | string | query | Ne |  |
| skip | number | query | Ne |  |

## Odgovor

Vraća: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Primjer

[inline-code-attrs-start title = 'get_webhooks Primjer'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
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
    event = client.WebhookEventName() # WebhookEventName |  (optional)
    domain = 'domain_example' # str |  (optional)
    source = client.WebhookSource() # WebhookSource |  (optional)
    skip = 3.4 # float |  (optional)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("The response of DefaultApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhooks: %s\n" % e)
[inline-code-end]