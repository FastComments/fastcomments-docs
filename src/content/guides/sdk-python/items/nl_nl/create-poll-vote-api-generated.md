Stem op een poll, of verplaats een bestaande stem naar een andere optie. Een stemmer heeft maximaal één stem per
poll, dus het opnieuw aanroepen voor dezelfde stemmer verplaatst hun stem in plaats van er een toe te voegen.

Dit volgt de poll-instellingen van de site: als stemmen alleen is ingesteld voor ingelogde gebruikers, wordt een stem met alleen een
anonUserId afgewezen, en anonieme stemmen worden per IP per poll beperkt in snelheid.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Response

Geeft terug: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_poll_vote_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'create_poll_vote Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_poll_vote_body import CreatePollVoteBody
from client.models.create_poll_vote_response import CreatePollVoteResponse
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
    create_poll_vote_body = client.CreatePollVoteBody() # CreatePollVoteBody | 

    try:
        api_response = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
        print("The response of DefaultApi->create_poll_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_poll_vote: %s\n" % e)
[inline-code-end]