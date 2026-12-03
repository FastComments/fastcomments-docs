## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nee |  |
| broadcastId | string | query | Nee |  |
| sso | string | query | Nee |  |

## Response

Geeft terug: [`VotePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/vote_poll_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'vote_poll Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import VotePollOptions
from client.models.vote_poll_body import VotePollBody
from client.models.vote_poll_response import VotePollResponse
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Open een context met een instantie van de API-client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    vote_poll_body = client.VotePollBody() # VotePollBody | 
    url_id = 'url_id_example' # str |  (optioneel)
    broadcast_id = 'broadcast_id_example' # str |  (optioneel)
    sso = 'sso_example' # str |  (optioneel)

    try:
        api_response = api_instance.vote_poll(tenant_id, comment_id, vote_poll_body, VotePollOptions(url_id=url_id, broadcast_id=broadcast_id, sso=sso))
        print("The response of PublicApi->vote_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->vote_poll: %s\n" % e)
[inline-code-end]