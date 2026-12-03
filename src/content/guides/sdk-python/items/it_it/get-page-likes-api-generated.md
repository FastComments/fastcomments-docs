Numero di like per una pagina, opzionalmente con gli utenti che hanno messo like.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| urlId | string | query | Sì |  |
| includeUserInfo | string | query | No | "public" esclude gli utenti con profili privati, "include-private" li include. |

## Risposta

Restituisce: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_likes_api_response.py)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_page_likes'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_likes_api_response import GetPageLikesAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
from client.rest import ApiException
from pprint import pprint

# La definizione dell'host è opzionale e il valore predefinito è https://fastcomments.com
# Vedere configuration.py per un elenco di tutti i parametri di configurazione supportati.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Il client deve configurare i parametri di autenticazione e autorizzazione
# in conformità con la politica di sicurezza del server API.
# Di seguito sono forniti esempi per ogni metodo di autenticazione, utilizzare l'esempio
# adatto al proprio caso d'uso.

# Configura l'autorizzazione con API key: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Decommentare qui sotto per impostare un prefisso (es. Bearer) per l'API key, se necessario
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Utilizzare un context con un'istanza del client API
with client.ApiClient(configuration) as api_client:
    # Creare un'istanza della classe API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" esclude gli utenti con profili privati, \"include-private\" li include. (opzionale)

    try:
        api_response = api_instance.get_page_likes(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_likes: %s\n" % e)
[inline-code-end]