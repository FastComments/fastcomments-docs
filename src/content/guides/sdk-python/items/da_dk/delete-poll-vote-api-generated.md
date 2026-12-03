Træk en stemme tilbage. Den indstilling, den blev afgivet på, får sin tælling tilbage.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| id | string | path | Ja |  |

## Svar

Returnerer: [`DeletePollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/delete_poll_vote_response.py)

## Eksempel

[inline-code-attrs-start title = 'delete_poll_vote Eksempel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.delete_poll_vote_response import DeletePollVoteResponse
from client.rest import ApiException
from pprint import pprint

# Det er valgfrit at definere værten og som standard bruges https://fastcomments.com
# Se configuration.py for en liste over alle understøttede konfigurationsparametre.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Klienten skal konfigurere autentificerings- og autorisationsparametrene
# i overensstemmelse med API-serverens sikkerhedspolitik.
# Eksempler på hver autentificeringsmetode er angivet nedenfor - brug det eksempel,
# der passer til din autentificeringsbrugssag.

# Konfigurer API-nøgleautentificering: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Fjern kommenteringen nedenfor for at opsætte præfiks (f.eks. Bearer) for API-nøglen, hvis nødvendigt
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Indtast en kontekst med en instans af API-klienten
with client.ApiClient(configuration) as api_client:
    # Opret en instans af API-klassen
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.delete_poll_vote(tenant_id, id)
        print("The response of DefaultApi->delete_poll_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->delete_poll_vote: %s\n" % e)
[inline-code-end]