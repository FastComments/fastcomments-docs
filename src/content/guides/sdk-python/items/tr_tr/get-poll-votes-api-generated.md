Bir anketin toplamlarının ardındaki bireysel oylar, eskiden yeniye doğru.

Bir anket bir yoruma aittir, bu nedenle oylar her zaman tek tek anket bazında okunur - commentId zorunludur. Bu, koleksiyonun zaten sahip olduğu indeksler üzerindeki her sorguyu korur.

Anketin gizlilik ayarına uyar: anonim bir anketin oyları okunamaz (poll-anonymous), ne burada ne de id ile.

## Parametreler

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | query | Yes |  |
| voterId | string | query | No |  |
| optionId | string | query | No |  |
| skip | integer | query | No |  |

## Yanıt

Döndürür: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_votes_response.py)

## Örnek

[inline-code-attrs-start title = 'get_poll_votes Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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