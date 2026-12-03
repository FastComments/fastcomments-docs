Geeft de webhooks weer die voor de tenant zijn geconfigureerd, zowel dashboard-beheerde rijen als API-subscriptions.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nee |  |
| domain | string | query | Nee |  |
| source | string | query | Nee |  |
| skip | number | query | Nee |  |

## Response

Retourneert: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_webhooks Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld
# dat past bij jouw auth-use case.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Haal de commentaarregels hieronder weg om een prefix in te stellen (bijv. Bearer) voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Geef een context op met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (optioneel)
    domain = 'domain_example' # str |  (optioneel)
    source = client.WebhookSource() # WebhookSource |  (optioneel)
    skip = 3.4 # float |  (optioneel)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("The response of DefaultApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhooks: %s\n" % e)
[inline-code-end]