## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Response

Geeft terug: [`GetPollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_poll Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_poll_response import GetPollResponse
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard wordt https://fastcomments.com gebruikt
# Zie configuration.py voor een lijst van alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld dat
# past bij jouw auth-usecase.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment hieronder om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 

    try:
        api_response = api_instance.get_poll(tenant_id, comment_id)
        print("The response of DefaultApi->get_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll: %s\n" % e)
[inline-code-end]