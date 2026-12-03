## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Der Tenant, für den Audit-Logs gelesen werden sollen. |
| limit | integer | query | Nein | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. |
| skip | integer | query | Nein | Wie viele Logs übersprungen werden sollen, für die Paginierung. |
| order | string | query | Nein | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). |
| after | integer | query | Nein |  |
| before | integer | query | Nein |  |
| username | string | query | Nein | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. |
| ip | string | query | Nein | Nur Ereignisse von dieser IP-Adresse zurückgeben. |
| crudType | string | query | Nein | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. |
| resourceName | string | query | Nein | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. |
| targetId | string | query | Nein | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. |
| target | string | query | Nein | Groß-/Kleinschreibung-unabhängige Teilzeichenfolgen-Übereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. |
| includeManagedTenants | boolean | query | Nein | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. |

## Antwort

Gibt zurück: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Beispiel

[inline-code-attrs-start title = 'get_audit_logs Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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
    tenant_id = 'tenant_id_example' # str | Der Tenant, für den Audit-Logs gelesen werden sollen.
    limit = 56 # int | Wie viele Logs zurückgegeben werden sollen. Maximal 10000, Standardwert 1000. (optional)
    skip = 56 # int | Wie viele Logs übersprungen werden sollen, für die Paginierung. (optional)
    order = client.SORTDIR() # SORTDIR | Sortierrichtung nach der Ereigniszeit. Standardwert ist DESC (neueste zuerst). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Nur Ereignisse zurückgeben, die von diesem Benutzernamen durchgeführt wurden. (optional)
    ip = 'ip_example' # str | Nur Ereignisse von dieser IP-Adresse zurückgeben. (optional)
    crud_type = 'crud_type_example' # str | Nur Ereignisse dieses Typs zurückgeben: c, r, u, d oder login. (optional)
    resource_name = 'resource_name_example' # str | Nur Ereignisse für diese Ressource zurückgeben, z. B. User oder Moderator. (optional)
    target_id = 'target_id_example' # str | Nur Ereignisse zurückgeben, deren betroffenes Objekt diese ID hat. (optional)
    target = 'target_example' # str | Groß-/Kleinschreibung-unabhängige Teilzeichenfolgen-Übereinstimmung mit dem Label des betroffenen Objekts, z. B. ein Benutzername oder eine E-Mail. (optional)
    include_managed_tenants = True # bool | Auch Ereignisse von Tenants zurückgeben, die dieser Tenant verwaltet. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]