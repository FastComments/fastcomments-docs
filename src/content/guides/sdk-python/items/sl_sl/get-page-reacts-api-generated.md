Števci reakcij po meri za stran, neobvezno z uporabniki, ki so reagirali.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| urlId | string | query | Da |  |
| includeUserInfo | string | query | Ne | "public" izključi uporabnike z zasebnimi profili, "include-private" jih vključi. |

## Odgovor

Vrne: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_reacts_api_response.py)

## Primer

[inline-code-attrs-start title = 'Primer get_page_reacts'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_reacts_api_response import GetPageReactsAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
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
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" izključi uporabnike z zasebnimi profili, \"include-private\" jih vključi. (optional)

    try:
        api_response = api_instance.get_page_reacts(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_reacts: %s\n" % e)
[inline-code-end]