Zet een batchtaak in de wachtrij die elke migratie van één migrate-pages-taak ongedaan maakt, nieuwste eerst. Beschikbaar gedurende 90 dagen.
Records die sinds de migratie zijn gewijzigd worden met rust gelaten, zodat een latere bewerking nooit wordt overschreven.
Poll GET /api/v1/batch-jobs/{batchJobId} voor de herstelde/overgeslagen aantallen.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| undoId | string | path | Ja |  |

## Response

Retourneert: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'undo_page_migrations Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven, gebruik het voorbeeld
# dat past bij jouw auth-gebruiksscenario.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Haal de commentaarregels hieronder weg om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    undo_id = 'undo_id_example' # str | 

    try:
        api_response = api_instance.undo_page_migrations(tenant_id, undo_id)
        print("The response of DefaultApi->undo_page_migrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->undo_page_migrations: %s\n" % e)
[inline-code-end]