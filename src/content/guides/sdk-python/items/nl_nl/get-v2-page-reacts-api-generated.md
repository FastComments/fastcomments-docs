## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nee |  |
| includeUserInfo | string | query | Nee | Indien ingesteld, worden de gebruikers voor elke react id geretourneerd (avatars en gebruikersnamen). Alleen "public" wordt geaccepteerd, waardoor privéprofielen worden weggelaten. |

## Response

Retourneert: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_v2_page_reacts.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_v2_page_reacts Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import GetV2PageReactsOptions
from client.models.get_v2_page_reacts import GetV2PageReacts
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Maak een context aan met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API klasse
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    sso = 'sso_example' # str |  (optioneel)
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | Indien ingesteld, worden de gebruikers voor elke react id geretourneerd (avatars en gebruikersnamen). Alleen \"public\" wordt geaccepteerd, waardoor privéprofielen worden weggelaten. (optioneel)

    try:
        api_response = api_instance.get_v2_page_reacts(tenant_id, url_id, GetV2PageReactsOptions(sso=sso, include_user_info=include_user_info))
        print("The response of PublicApi->get_v2_page_reacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->get_v2_page_reacts: %s\n" % e)
[inline-code-end]