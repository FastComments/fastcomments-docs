Trek een stem in. De optie waarop is gestemd krijgt zijn telling terug.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| id | string | path | Ja |  |

## Response

Retourneert: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/delete_poll_vote_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'delete_poll_vote Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.delete_poll_vote_response import DeletePollVoteResponse
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld
# dat past bij jouw auth-gebruiksscenario.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment hieronder om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.delete_poll_vote(tenant_id, id)
        print("The response of DefaultApi->delete_poll_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->delete_poll_vote: %s\n" % e)
[inline-code-end]