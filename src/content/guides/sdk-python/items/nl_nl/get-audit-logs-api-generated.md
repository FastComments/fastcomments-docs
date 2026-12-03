## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | De tenant waarvoor audit logs gelezen worden. |
| limit | integer | query | Nee | Hoeveel logs er teruggegeven worden. Maximaal 10000, standaard 1000. |
| skip | integer | query | Nee | Hoeveel logs er overgeslagen worden, voor paginering. |
| order | string | query | Nee | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). |
| after | integer | query | Nee |  |
| before | integer | query | Nee |  |
| username | string | query | Nee | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. |
| ip | string | query | Nee | Geef alleen gebeurtenissen terug van dit IP-adres. |
| crudType | string | query | Nee | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. |
| resourceName | string | query | Nee | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. |
| targetId | string | query | Nee | Geef alleen gebeurtenissen terug waarvan het getroffen object deze id heeft. |
| target | string | query | Nee | Hoofdletterongevoelige substring-match op het label van het getroffen object, bijv. een gebruikersnaam of e-mailadres. |
| includeManagedTenants | boolean | query | Nee | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. |

## Response

Geeft terug: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Voorbeeld

[inline-code-attrs-start title = 'get_audit_logs Voorbeeld'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Het definiëren van de host is optioneel en standaard is dit https://fastcomments.com
# Zie configuration.py voor een lijst met alle ondersteunde configuratieparameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# De client moet de authenticatie- en autorisatieparameters configureren
# in overeenstemming met het beveiligingsbeleid van de API-server.
# Voorbeelden voor elke auth-methode worden hieronder gegeven; gebruik het voorbeeld
# dat past bij jouw auth-usecase.

# Configureer API key autorisatie: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Haal de commentaarmarkering hieronder weg om een prefix (bijv. Bearer) in te stellen voor de API key, indien nodig
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Gebruik een context met een instantie van de API client
with client.ApiClient(configuration) as api_client:
    # Maak een instantie van de API-klasse
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | De tenant waarvoor audit logs gelezen worden.
    limit = 56 # int | Hoeveel logs er teruggegeven worden. Maximaal 10000, standaard 1000. (optional)
    skip = 56 # int | Hoeveel logs er overgeslagen worden, voor paginering. (optional)
    order = client.SORTDIR() # SORTDIR | Sorteerrichting op de gebeurtenistijd. Standaard DESC (nieuwste eerst). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Geef alleen gebeurtenissen terug die door deze gebruikersnaam zijn uitgevoerd. (optional)
    ip = 'ip_example' # str | Geef alleen gebeurtenissen terug van dit IP-adres. (optional)
    crud_type = 'crud_type_example' # str | Geef alleen gebeurtenissen van dit type terug: c, r, u, d, of login. (optional)
    resource_name = 'resource_name_example' # str | Geef alleen gebeurtenissen terug voor deze resource, bijv. User of Moderator. (optional)
    target_id = 'target_id_example' # str | Geef alleen gebeurtenissen terug waarvan het getroffen object deze id heeft. (optional)
    target = 'target_example' # str | Hoofdletterongevoelige substring-match op het label van het getroffen object, bijv. een gebruikersnaam of e-mailadres. (optional)
    include_managed_tenants = True # bool | Geef ook gebeurtenissen terug van tenants die deze tenant beheert. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]