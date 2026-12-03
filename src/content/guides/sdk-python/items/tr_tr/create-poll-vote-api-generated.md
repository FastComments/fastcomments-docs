Bir ankete oy verin veya mevcut bir oyu farklı bir seçeneğe taşıyın. Bir seçmenin anket başına en fazla bir oyu vardır, bu nedenle aynı seçmen için bu çağrının tekrar yapılması yeni bir oy eklemek yerine mevcut oyunu taşır.

Bu, sitenin anket ayarlarına uyar: oylama yalnızca giriş yapmış kullanıcılarla sınırlıysa, yalnızca bir anonUserId içeren oy reddedilir ve anonim oylar IP başına anket başına hız sınırına tabidir.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |

## Yanıt

Döndürür: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_poll_vote_response.py)

## Örnek

[inline-code-attrs-start title = 'create_poll_vote Örneği'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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