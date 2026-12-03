## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui | Le tenant pour lequel lire les journaux d'audit. |
| limit | integer | query | Non | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. |
| skip | integer | query | Non | Nombre de journaux à ignorer, pour la pagination. |
| order | string | query | Non | Sens de tri sur l'heure de l'événement. DESC par défaut (plus récents en premier). |
| after | integer | query | Non |  |
| before | integer | query | Non |  |
| username | string | query | Non | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. |
| ip | string | query | Non | Renvoyer uniquement les événements provenant de cette adresse IP. |
| crudType | string | query | Non | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. |
| resourceName | string | query | Non | Renvoyer uniquement les événements pour cette ressource, par ex. User ou Moderator. |
| targetId | string | query | Non | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. |
| target | string | query | Non | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par ex. un nom d'utilisateur ou un e-mail. |
| includeManagedTenants | boolean | query | Non | Renvoyer également les événements des tenants gérés par ce tenant. |

## Réponse

Renvoie : [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Exemple

[inline-code-attrs-start title = 'Exemple get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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
    tenant_id = 'tenant_id_example' # str | Le tenant pour lequel lire les journaux d'audit.
    limit = 56 # int | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. (optional)
    skip = 56 # int | Nombre de journaux à ignorer, pour la pagination. (optional)
    order = client.SORTDIR() # SORTDIR | Sens de tri sur l'heure de l'événement. DESC par défaut (plus récents en premier). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. (optional)
    ip = 'ip_example' # str | Renvoyer uniquement les événements provenant de cette adresse IP. (optional)
    crud_type = 'crud_type_example' # str | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. (optional)
    resource_name = 'resource_name_example' # str | Renvoyer uniquement les événements pour cette ressource, par ex. User ou Moderator. (optional)
    target_id = 'target_id_example' # str | Renvoyer uniquement les événements dont l'objet affecté a cet identifiant. (optional)
    target = 'target_example' # str | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par ex. un nom d'utilisateur ou un e-mail. (optional)
    include_managed_tenants = True # bool | Renvoyer également les événements des tenants gérés par ce tenant. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]