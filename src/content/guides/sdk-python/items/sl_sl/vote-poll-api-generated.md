## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| commentId | string | path | Da |  |
| urlId | string | query | Ne |  |
| broadcastId | string | query | Ne |  |
| sso | string | query | Ne |  |

## Odgovor

Vrne: [`VotePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/vote_poll_response.py)

## Primer

[inline-code-attrs-start title = 'Primer vote_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import VotePollOptions
from client.models.vote_poll_body import VotePollBody
from client.models.vote_poll_response import VotePollResponse
from client.rest import ApiException
from pprint import pprint

# Določitev gostitelja je neobvezna in privzeto je https://fastcomments.com
# Glej configuration.py za seznam vseh podprtih konfiguracijskih parametrov.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Vnesite kontekst z instanco API odjemalca
with client.ApiClient(configuration) as api_client:
    # Ustvarite instanco API razreda
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    vote_poll_body = client.VotePollBody() # VotePollBody | 
    url_id = 'url_id_example' # str |  (neobvezno)
    broadcast_id = 'broadcast_id_example' # str |  (neobvezno)
    sso = 'sso_example' # str |  (neobvezno)

    try:
        api_response = api_instance.vote_poll(tenant_id, comment_id, vote_poll_body, VotePollOptions(url_id=url_id, broadcast_id=broadcast_id, sso=sso))
        print("Odgovor od PublicApi->vote_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Izjema pri klicu PublicApi->vote_poll: %s\n" % e)
[inline-code-end]