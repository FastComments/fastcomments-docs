Zadania wsadowe dzierżawcy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| type | string | query | Nie | Tylko zadania tego typu, na przykład migrate-pages. |
| status | string | query | Nie | Tylko zadania w tym statusie: requested, running, success lub failed. |
| skip | integer | query | Nie | Ile zadań pominąć, dla stronicowania. |

## Odpowiedź

Zwraca: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Przykład

[inline-code-attrs-start title = 'Przykład get_batch_jobs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Definiowanie hosta jest opcjonalne i domyślnie ustawione na https://fastcomments.com
# Zobacz configuration.py, aby uzyskać listę wszystkich obsługiwanych parametrów konfiguracji.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klient musi skonfigurować parametry uwierzytelniania i autoryzacji
# zgodnie z polityką bezpieczeństwa serwera API.
# Przykłady dla każdej metody uwierzytelniania znajdują się poniżej, użyj przykładu,
# który spełnia Twój przypadek użycia uwierzytelniania.

# Konfiguracja autoryzacji kluczem API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Odkomentuj poniżej, aby ustawić prefiks (np. Bearer) dla klucza API, jeśli to konieczne
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Użyj kontekstu z instancją klienta API
with client.ApiClient(configuration) as api_client:
    # Utwórz instancję klasy API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Tylko zadania tego typu, na przykład migrate-pages. (opcjonalne)
    status = 'status_example' # str | Tylko zadania w tym statusie: requested, running, success lub failed. (opcjonalne)
    skip = 56 # int | Ile zadań pominąć, dla stronicowania. (opcjonalne)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]