## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Najemnik, za katerega želimo prebrati revizijske dnevnike. |
| limit | integer | query | Ne | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. |
| skip | integer | query | Ne | Koliko dnevnikov preskočiti, za straničenje. |
| order | string | query | Ne | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrni samo dogodke, ki jih je izvedel ta uporabniški račun. |
| ip | string | query | Ne | Vrni samo dogodke s tega IP naslova. |
| crudType | string | query | Ne | Vrni samo dogodke te vrste: c, r, u, d ali login. |
| resourceName | string | query | Ne | Vrni samo dogodke za ta vir, npr. User ali Moderator. |
| targetId | string | query | Ne | Vrni samo dogodke, kjer ima prizadeti objekt ta id. |
| target | string | query | Ne | Neobčutljiva na velikost črk podniz na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. |
| includeManagedTenants | boolean | query | Ne | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. |

## Odgovor

Vrne: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Primer

[inline-code-attrs-start title = 'Primer get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Določitev gostitelja je neobvezna in privzeto je https://fastcomments.com
# Za seznam vseh podprtih konfiguracijskih parametrov glejte configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Odjemalec mora konfigurirati parametre overjanja in avtorizacije
# v skladu z varnostno politiko API strežnika.
# Spodaj so primeri za vsako metodo overjanja, uporabite primer,
# ki ustreza vašemu primeru uporabe.

# Konfiguracija overjanja z API ključem: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Odkomentirajte spodaj za nastavitev predpone (npr. Bearer) za API ključ, če je potrebno
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Vnesite kontekst z instanco API odjemalca
with client.ApiClient(configuration) as api_client:
    # Ustvarite instanco API razreda
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Najemnik, za katerega želimo prebrati revizijske dnevnike.
    limit = 56 # int | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. (neobvezno)
    skip = 56 # int | Koliko dnevnikov preskočiti, za straničenje. (neobvezno)
    order = client.SORTDIR() # SORTDIR | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej). (neobvezno)
    after = 56 # int |  (neobvezno)
    before = 56 # int |  (neobvezno)
    username = 'username_example' # str | Vrni samo dogodke, ki jih je izvedel ta uporabniški račun. (neobvezno)
    ip = 'ip_example' # str | Vrni samo dogodke s tega IP naslova. (neobvezno)
    crud_type = 'crud_type_example' # str | Vrni samo dogodke te vrste: c, r, u, d ali login. (neobvezno)
    resource_name = 'resource_name_example' # str | Vrni samo dogodke za ta vir, npr. User ali Moderator. (neobvezno)
    target_id = 'target_id_example' # str | Vrni samo dogodke, kjer ima prizadeti objekt ta id. (neobvezno)
    target = 'target_example' # str | Neobčutljiva na velikost črk podniz na oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. (neobvezno)
    include_managed_tenants = True # bool | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. (neobvezno)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]