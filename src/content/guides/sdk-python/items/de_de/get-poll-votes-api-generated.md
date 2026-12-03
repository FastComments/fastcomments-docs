Die einzelnen Stimmen hinter den Zählern einer Umfrage, älteste zuerst.

Eine Umfrage gehört zu einem Kommentar, daher werden die Stimmen immer eine Umfrage nach der anderen gelesen - commentId ist erforderlich. So bleibt jede Abfrage auf den Indizes, die die Collection bereits hat.

Beachtet die Datenschutseinstellung der Umfrage: Die Stimmen einer anonymen Umfrage können nicht gelesen werden (poll-anonymous), weder hier noch per ID.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | query | Ja |  |
| voterId | string | query | Nein |  |
| optionId | string | query | Nein |  |
| skip | integer | query | Nein |  |

## Antwort

Gibt zurück: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_votes_response.py)

## Beispiel

[inline-code-attrs-start title = 'get_poll_votes Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetPollVotesOptions
from client.models.get_poll_votes_response import GetPollVotesResponse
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
    comment_id = 'comment_id_example' # str | 
    voter_id = 'voter_id_example' # str |  (optional)
    option_id = 'option_id_example' # str |  (optional)
    skip = 56 # int |  (optional)

    try:
        api_response = api_instance.get_poll_votes(tenant_id, comment_id, GetPollVotesOptions(voter_id=voter_id, option_id=option_id, skip=skip))
        print("The response of DefaultApi->get_poll_votes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll_votes: %s\n" % e)
[inline-code-end]