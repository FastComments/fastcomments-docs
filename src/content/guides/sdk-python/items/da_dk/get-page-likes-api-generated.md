Like-antal for en side, eventuelt med de brugere, der har liket den.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| urlId | string | query | Ja |  |
| includeUserInfo | string | query | Nej | "public" udelader brugere med private profiler, "include-private" inkluderer dem. |

## Svar

Returnerer: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_likes_api_response.py)

## Eksempel

[inline-code-attrs-start title = 'get_page_likes Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_likes_api_response import GetPageLikesAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# Det er valgfrit at definere værten, og den default er til https://fastcomments.com
# Se configuration.py for en liste over alle understøttede konfigurationsparametre.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klienten skal konfigurere autentificerings- og autorisationsparametrene
# i overensstemmelse med API-serverens sikkerhedspolitik.
# Der er eksempler på hver autentificeringsmetode nedenfor - brug det eksempel,
# der passer til din autentificeringssag.

# Konfigurer API-nøgleautentificering: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Udkommenter nedenstående for at opsætte et præfiks (f.eks. Bearer) til API-nøglen, hvis nødvendigt
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Brug en kontekst med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" udelader brugere med private profiler, \"include-private\" inkluderer dem. (valgfrit)

    try:
        api_response = api_instance.get_page_likes(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_likes: %s\n" % e)
[inline-code-end]