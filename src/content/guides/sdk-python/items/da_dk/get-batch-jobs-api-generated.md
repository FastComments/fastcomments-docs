Lejerens batchjobs (imports, eksporter, sidemigreringer...), nyeste først.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nej | Kun jobs af denne type, for eksempel migrate-pages. |
| status | string | query | Nej | Kun jobs med denne status: requested, running, success eller failed. |
| skip | integer | query | Nej | Hvor mange jobs der skal springes over, til paginering. |

## Svar

Returnerer: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Eksempel

[inline-code-attrs-start title = 'get_batch_jobs Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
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
# der passer til din autentificeringsbrugssag.

# Konfigurer API-nøgleautentificering: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Udkommenter nedenstående for at opsætte et præfiks (f.eks. Bearer) for API-nøglen, hvis nødvendigt
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Indtast en kontekst med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Kun jobs af denne type, for eksempel migrate-pages. (optional)
    status = 'status_example' # str | Kun jobs med denne status: requested, running, success eller failed. (optional)
    skip = 56 # int | Hvor mange jobs der skal springes over, til paginering. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]