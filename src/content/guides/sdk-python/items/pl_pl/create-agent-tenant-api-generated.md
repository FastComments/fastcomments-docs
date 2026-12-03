Tworzy nowe konto próbne dla agenta AI bez rejestracji przez człowieka. Do wywołania tego endpointu nie jest potrzebny klucz API.

Odpowiedź zawiera identyfikator tenanta, klucz API działający natychmiast względem REST API i serwera MCP oraz URL do przejęcia konta (claim URL). Przekaż claim URL człowiekowi, dla którego pracujesz: otwarcie go będąc zalogowanym do FastComments przypisuje konto do tej osoby. Konta nieprzejęte, wraz z ich kluczami, są usuwane 72 godziny po utworzeniu. Do momentu przejęcia konto ma standardowe limity wersji próbnej.

## Odpowiedź

Zwraca: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Przykład

[inline-code-attrs-start title = 'Przykład create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_agent_tenant_body import CreateAgentTenantBody
from client.models.create_agent_tenant_response import CreateAgentTenantResponse
from client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://fastcomments.com
# See configuration.py for a list of all supported configuration parameters.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Enter a context with an instance of the API client
with client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = client.DefaultApi(api_client)
    create_agent_tenant_body = client.CreateAgentTenantBody() # CreateAgentTenantBody | 

    try:
        api_response = api_instance.create_agent_tenant(create_agent_tenant_body)
        print("The response of DefaultApi->create_agent_tenant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_agent_tenant: %s\n" % e)
[inline-code-end]