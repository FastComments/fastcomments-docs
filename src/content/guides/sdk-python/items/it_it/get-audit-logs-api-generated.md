## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì | Il tenant per cui leggere i log di audit. |
| limit | integer | query | No | Quanti log restituire. Massimo 10000, predefinito 1000. |
| skip | integer | query | No | Quanti log saltare, per la paginazione. |
| order | string | query | No | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Restituire solo gli eventi eseguiti da questo nome utente. |
| ip | string | query | No | Restituire solo gli eventi provenienti da questo indirizzo IP. |
| crudType | string | query | No | Restituire solo gli eventi di questo tipo: c, r, u, d o login. |
| resourceName | string | query | No | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator. |
| targetId | string | query | No | Restituire solo gli eventi il cui oggetto interessato ha questo id. |
| target | string | query | No | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. |
| includeManagedTenants | boolean | query | No | Restituire anche gli eventi dei tenant gestiti da questo tenant. |

## Risposta

Restituisce: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Il tenant per cui leggere i log di audit.
    limit = 56 # int | Quanti log restituire. Massimo 10000, predefinito 1000. (optional)
    skip = 56 # int | Quanti log saltare, per la paginazione. (optional)
    order = client.SORTDIR() # SORTDIR | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Restituire solo gli eventi eseguiti da questo nome utente. (optional)
    ip = 'ip_example' # str | Restituire solo gli eventi provenienti da questo indirizzo IP. (optional)
    crud_type = 'crud_type_example' # str | Restituire solo gli eventi di questo tipo: c, r, u, d o login. (optional)
    resource_name = 'resource_name_example' # str | Restituire solo gli eventi per questa risorsa, ad es. User o Moderator. (optional)
    target_id = 'target_id_example' # str | Restituire solo gli eventi il cui oggetto interessato ha questo id. (optional)
    target = 'target_example' # str | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. (optional)
    include_managed_tenants = True # bool | Restituire anche gli eventi dei tenant gestiti da questo tenant. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]