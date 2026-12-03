## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak | Dzierżawa, dla której mają zostać odczytane dzienniki audytu. |
| limit | integer | query | Nie | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. |
| skip | integer | query | Nie | Ile dzienników pominąć, dla stronicowania. |
| order | string | query | Nie | Kierunek sortowania po czasie zdarzenia. Domyślnie DESC (od najnowszych). |
| after | integer | query | Nie |  |
| before | integer | query | Nie |  |
| username | string | query | Nie | Zwróć tylko zdarzenia wykonane przez tego użytkownika. |
| ip | string | query | Nie | Zwróć tylko zdarzenia z tego adresu IP. |
| crudType | string | query | Nie | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. |
| resourceName | string | query | Nie | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. |
| targetId | string | query | Nie | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. |
| target | string | query | Nie | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub adres e-mail. |
| includeManagedTenants | boolean | query | Nie | Zwróć także zdarzenia z dzierżaw zarządzanych przez tę dzierżawę. |

## Odpowiedź

Zwraca: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Przykład

[inline-code-attrs-start title = 'Przykład get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Definiowanie hosta jest opcjonalne i domyślnie ustawione na https://fastcomments.com
# Zobacz configuration.py, aby uzyskać listę wszystkich obsługiwanych parametrów konfiguracji.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klient musi skonfigurować parametry uwierzytelniania i autoryzacji
# zgodnie z polityką bezpieczeństwa serwera API.
# Przykłady dla każdej metody uwierzytelniania znajdują się poniżej — użyj przykładu,
# który odpowiada Twojemu przypadkowi użycia.

# Skonfiguruj autoryzację kluczem API: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Odkomentuj poniższą linię, aby ustawić prefiks (np. Bearer) dla klucza API, jeśli to konieczne
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Wejdź do kontekstu z instancją klienta API
with client.ApiClient(configuration) as api_client:
    # Utwórz instancję klasy API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Dzierżawa, dla której mają zostać odczytane dzienniki audytu.
    limit = 56 # int | Ile dzienników zwrócić. Maksymalnie 10000, domyślnie 1000. (opcjonalne)
    skip = 56 # int | Ile dzienników pominąć, dla stronicowania. (opcjonalne)
    order = client.SORTDIR() # SORTDIR | Kierunek sortowania po czasie zdarzenia. Domyślnie DESC (od najnowszych). (opcjonalne)
    after = 56 # int |  (opcjonalne)
    before = 56 # int |  (opcjonalne)
    username = 'username_example' # str | Zwróć tylko zdarzenia wykonane przez tego użytkownika. (opcjonalne)
    ip = 'ip_example' # str | Zwróć tylko zdarzenia z tego adresu IP. (opcjonalne)
    crud_type = 'crud_type_example' # str | Zwróć tylko zdarzenia tego typu: c, r, u, d lub login. (opcjonalne)
    resource_name = 'resource_name_example' # str | Zwróć tylko zdarzenia dla tego zasobu, np. User lub Moderator. (opcjonalne)
    target_id = 'target_id_example' # str | Zwróć tylko zdarzenia, których dotknięty obiekt ma ten identyfikator. (opcjonalne)
    target = 'target_example' # str | Dopasowanie podciągu bez rozróżniania wielkości liter na etykiecie dotkniętego obiektu, np. nazwa użytkownika lub adres e-mail. (opcjonalne)
    include_managed_tenants = True # bool | Zwróć także zdarzenia z dzierżaw zarządzanych przez tę dzierżawę. (opcjonalne)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]