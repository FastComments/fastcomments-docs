Sætter et batch-job i kø, der flytter kommentarer, sider og relaterede poster fra én urlId eller domæne til en anden.
"urlId"-migreringer matcher kun den præcise urlId. "domain"-migreringer finder/erstatter værdien i hver urlId og url.
Poll GET /api/v1/batch-jobs/{batchJobId}: når jobbet er færdigt, indeholder det resultater for hver migrering samt et undoId.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Svar

Returnerer: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Eksempel

[inline-code-attrs-start title = 'migrate_pages Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.migrate_api_pages_data import MigrateAPIPagesData
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Det er valgfrit at definere hosten, og den default er til https://fastcomments.com
# Se configuration.py for en liste over alle understøttede konfigurationsparametre.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klienten skal konfigurere autentificerings- og autorisationsparametrene
# i overensstemmelse med API-serverens sikkerhedspolitik.
# Der er eksempler for hver autentificeringsmetode nedenfor - brug det eksempel,
# der passer til din autentificeringssag.

# Konfigurer API-nøgle-autentificering: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Fjern kommenteringen nedenfor for at opsætte et præfiks (f.eks. Bearer) til API-nøglen, hvis nødvendigt
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Indgå i en context med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    migrate_api_pages_data = client.MigrateAPIPagesData() # MigrateAPIPagesData | 

    try:
        api_response = api_instance.migrate_pages(tenant_id, migrate_api_pages_data)
        print("The response of DefaultApi->migrate_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->migrate_pages: %s\n" % e)
[inline-code-end]