## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sí | El tenant del que se leerán los registros de auditoría. |
| limit | integer | query | No | Cuántos registros devolver. Máximo 10000, por defecto 1000. |
| skip | integer | query | No | Cuántos registros omitir, para paginación. |
| order | string | query | No | Dirección de ordenación por la hora del evento. Por defecto DESC (más recientes primero). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Devolver solo eventos realizados por este nombre de usuario. |
| ip | string | query | No | Devolver solo eventos de esta dirección IP. |
| crudType | string | query | No | Devolver solo eventos de este tipo: c, r, u, d o login. |
| resourceName | string | query | No | Devolver solo eventos para este recurso, p. ej. User o Moderator. |
| targetId | string | query | No | Devolver solo eventos cuyo objeto afectado tenga este id. |
| target | string | query | No | Coincidencia de subcadena sin distinción de mayúsculas en la etiqueta del objeto afectado, p. ej. un nombre de usuario o correo electrónico. |
| includeManagedTenants | boolean | query | No | Devolver también eventos de los tenants que este tenant gestiona. |

## Respuesta

Devuelve: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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
    tenant_id = 'tenant_id_example' # str | The tenant to read audit logs for.
    limit = 56 # int | How many logs to return. Max 10000, defaults to 1000. (optional)
    skip = 56 # int | How many logs to skip, for paging. (optional)
    order = client.SORTDIR() # SORTDIR | Sort direction on the event time. Defaults to DESC (newest first). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Only return events performed by this username. (optional)
    ip = 'ip_example' # str | Only return events from this IP address. (optional)
    crud_type = 'crud_type_example' # str | Only return events of this type: c, r, u, d, or login. (optional)
    resource_name = 'resource_name_example' # str | Only return events for this resource, e.g. User or Moderator. (optional)
    target_id = 'target_id_example' # str | Only return events whose affected object has this id. (optional)
    target = 'target_example' # str | Case-insensitive substring match on the affected object's label, e.g. a username or email. (optional)
    include_managed_tenants = True # bool | Also return events from tenants this tenant manages. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]