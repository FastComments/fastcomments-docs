Uvrsti paketno opravilo, ki premakne komentarje, strani in povezane zapise z enega urlId ali domene na drugega.
Migracije "urlId" se ujemajo samo z natančnim urlId. Migracije "domain" poiščejo/zamenjajo vrednost v vsakem urlId in url.
Anketiraj GET /api/v1/batch-jobs/{batchJobId}: ko je opravljeno, vsebuje rezultate posameznih migracij in undoId.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |

## Odgovor

Vrne: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Primer

[inline-code-attrs-start title = 'migrate_pages Primer'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.migrate_api_pages_data import MigrateAPIPagesData
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Določitev gostitelja je neobvezna in privzeto je https://fastcomments.com
# Glej configuration.py za seznam vseh podprtih konfiguracijskih parametrov.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Odjemalec mora nastaviti parametre overjanja in avtorizacije
# v skladu z varnostno politiko API strežnika.
# Spodaj so primeri za vsako metodo overjanja, uporabi primer,
# ki ustreza tvoji uporabi.

# Nastavi overjanje z API ključem: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Odkomentiraj spodaj za nastavitev predpone (npr. Bearer) za API ključ, če je potrebno
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Uporabi kontekst z instanco API odjemalca
with client.ApiClient(configuration) as api_client:
    # Ustvari instanco API razreda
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