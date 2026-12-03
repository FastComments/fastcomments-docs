De batchtaken van de tenant (imports, exports, paginamigraties...), nieuwste eerst.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nee | Alleen taken van dit type, bijvoorbeeld migrate-pages. |
| status | string | query | Nee | Alleen taken met deze status: requested, running, success of failed. |
| skip | integer | query | Nee | Hoeveel taken er overgeslagen moeten worden, voor paginering. |

## Response

Geeft terug: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_batch_jobs Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld dat
# past bij jouw auth-use-case.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Haal de commentaarregels hieronder uit het commentaar om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Alleen taken van dit type, bijvoorbeeld migrate-pages. (optional)
    status = 'status_example' # str | Alleen taken met deze status: requested, running, success of failed. (optional)
    skip = 56 # int | Hoeveel taken er overgeslagen moeten worden, voor paginering. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]