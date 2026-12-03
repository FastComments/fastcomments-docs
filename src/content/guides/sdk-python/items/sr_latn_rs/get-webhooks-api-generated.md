Izlistava vebhukove konfigurisane za zakupca, uključujući i redove upravljane preko kontrolne table i API pretplate.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| domain | string | query | Ne |  |
| source | string | query | Ne |  |
| skip | number | query | Ne |  |

## Odgovor

Vraća: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Primer

[inline-code-attrs-start title = 'get_webhooks Primer'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
from client.rest import ApiException
from pprint import pprint

# Definisanje hosta je opcionalno i podrazumevano je https://fastcomments.com
# Pogledajte configuration.py za listu svih podržanih konfiguracionih parametara.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klijent mora da konfiguriše parametre autentifikacije i autorizacije
# u skladu sa bezbednosnom politikom API servera.
# Primeri za svaki metod autentifikacije su dati u nastavku, koristite primer
# koji odgovara vašem slučaju upotrebe.

# Konfiguriši API ključ autorizaciju: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Otkomentarišite ispod da podesite prefiks (npr. Bearer) za API ključ, ako je potrebno
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Unesite kontekst sa instancom API klijenta
with client.ApiClient(configuration) as api_client:
    # Kreirajte instancu API klase
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (optional)
    domain = 'domain_example' # str |  (optional)
    source = client.WebhookSource() # WebhookSource |  (optional)
    skip = 3.4 # float |  (optional)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("The response of DefaultApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhooks: %s\n" % e)
[inline-code-end]