Wer für welche Option abgestimmt hat. Anonyme Umfragen werden nie beantwortet, Umfragen nur für Admins werden nur für einen Admin oder Moderator beantwortet.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nein |  |
| page | integer | query | Nein |  |
| search | string | query | Nein |  |
| sso | string | query | Nein |  |

## Antwort

Gibt zurück: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_voter_names_success_response.py)

## Beispiel

[inline-code-attrs-start title = 'get_poll_voters Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetPollVotersOptions
from client.models.get_poll_voter_names_success_response import GetPollVoterNamesSuccessResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    url_id = 'url_id_example' # str |  (optional)
    page = 56 # int |  (optional)
    search = 'search_example' # str |  (optional)
    sso = 'sso_example' # str |  (optional)

    try:
        api_response = api_instance.get_poll_voters(tenant_id, comment_id, GetPollVotersOptions(url_id=url_id, page=page, search=search, sso=sso))
        print("The response of PublicApi->get_poll_voters:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_poll_voters: %s\n" % e)
[inline-code-end]