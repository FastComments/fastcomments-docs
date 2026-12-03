Recente reacties in exact dezelfde vorm als webhook-leveringen gebruiken, voor het bouwen van integraties (bijvoorbeeld Zapier
voorbeeldgegevens). Elke event levert hetzelfde commentaarobject, dus `event` hoeft alleen maar geldig te zijn.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| event | string | query | Nee |  |
| limit | number | query | Nee |  |

## Response

Geeft terug: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhook_sample_payloads_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_webhook_sample_payloads Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhookSamplePayloadsOptions
from client.models.get_webhook_sample_payloads_response import GetWebhookSamplePayloadsResponse
from client.models.webhook_event_name import WebhookEventName
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld dat
# past bij jouw auth-use case.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Haal de commentaarregels hieronder weg om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (optioneel)
    limit = 3.4 # float |  (optioneel)

    try:
        api_response = api_instance.get_webhook_sample_payloads(tenant_id, GetWebhookSamplePayloadsOptions(event=event, limit=limit))
        print("The response of DefaultApi->get_webhook_sample_payloads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhook_sample_payloads: %s\n" % e)
[inline-code-end]