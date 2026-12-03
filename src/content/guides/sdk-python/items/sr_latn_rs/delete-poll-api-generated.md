Uklonite anketu sa njenog komentara, zajedno sa svim datim glasovima. Sam komentar ostaje nepromenjen.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| commentId | string | path | Da |  |

## Odgovor

Vraća: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/api_empty_response.py)

## Primer

[inline-code-attrs-start title = 'delete_poll primer'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.api_empty_response import APIEmptyResponse
from client.rest import ApiException
from pprint import pprint

# Definisanje hosta je opciono i podrazumeva https://fastcomments.com
# Pogledajte configuration.py za listu svih podržanih konfiguracionih parametara.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klijent mora da konfiguriše parametre autentifikacije i autorizacije
# u skladu sa bezbednosnom politikom API servera.
# Primeri za svaki metod autentifikacije su dati ispod, koristite primer
# koji odgovara vašem slučaju upotrebe.

# Konfiguriši API ključ autorizaciju: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Otkomentarišite ispod za podešavanje prefiksa (npr. Bearer) za API ključ, po potrebi
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Unesite kontekst sa instancom API klijenta
with client.ApiClient(configuration) as api_client:
    # Kreirajte instancu API klase
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 

    try:
        api_response = api_instance.delete_poll(tenant_id, comment_id)
        print("The response of DefaultApi->delete_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->delete_poll: %s\n" % e)
[inline-code-end]