## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Tenanten, som audit-loggene skal læses for. |
| limit | integer | query | Nej | Hvor mange logs der skal returneres. Maks. 10000, som standard 1000. |
| skip | integer | query | Nej | Hvor mange logs der skal springes over, til paginering. |
| order | string | query | Nej | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). |
| after | integer | query | Nej |  |
| before | integer | query | Nej |  |
| username | string | query | Nej | Returner kun hændelser udført af dette brugernavn. |
| ip | string | query | Nej | Returner kun hændelser fra denne IP-adresse. |
| crudType | string | query | Nej | Returner kun hændelser af denne type: c, r, u, d eller login. |
| resourceName | string | query | Nej | Returner kun hændelser for denne ressource, f.eks. User eller Moderator. |
| targetId | string | query | Nej | Returner kun hændelser, hvis berørte objekt har dette id. |
| target | string | query | Nej | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. |
| includeManagedTenants | boolean | query | Nej | Returner også hændelser fra tenants, som denne tenant administrerer. |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Eksempel

[inline-code-attrs-start title = 'get_audit_logs Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Det er valgfrit at definere værten, og som standard bruges https://fastcomments.com
# Se configuration.py for en liste over alle understøttede konfigurationsparametre.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klienten skal konfigurere autentificerings- og autorisationsparametrene
# i overensstemmelse med API-serverens sikkerhedspolitik.
# Der er eksempler for hver autentificeringsmetode nedenfor - brug det eksempel,
# der passer til din autentificeringssituation.

# Konfigurer API-nøgle-autentificering: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Fjern kommenteringen nedenfor for at opsætte præfiks (f.eks. Bearer) til API-nøglen, hvis nødvendigt
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Indtast en kontekst med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Tenanten, som audit-loggene skal læses for.
    limit = 56 # int | Hvor mange logs der skal returneres. Maks. 10000, som standard 1000. (optional)
    skip = 56 # int | Hvor mange logs der skal springes over, til paginering. (optional)
    order = client.SORTDIR() # SORTDIR | Sorteringsretning på hændelsestidspunktet. Som standard DESC (nyeste først). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Returner kun hændelser udført af dette brugernavn. (optional)
    ip = 'ip_example' # str | Returner kun hændelser fra denne IP-adresse. (optional)
    crud_type = 'crud_type_example' # str | Returner kun hændelser af denne type: c, r, u, d eller login. (optional)
    resource_name = 'resource_name_example' # str | Returner kun hændelser for denne ressource, f.eks. User eller Moderator. (optional)
    target_id = 'target_id_example' # str | Returner kun hændelser, hvis berørte objekt har dette id. (optional)
    target = 'target_example' # str | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. (optional)
    include_managed_tenants = True # bool | Returner også hændelser fra tenants, som denne tenant administrerer. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]