Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene l'id del tenant, una API key che funziona immediatamente con la REST API e il server MCP, e un URL di claim. Fornisci l'URL di claim alla persona per cui stai lavorando: aprendolo mentre si è connessi a FastComments, l'account viene associato a lei. Gli account non rivendicati, e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Fino al claim, l'account ha i limiti standard della versione di prova.

## Response

Restituisce: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Esempio

[inline-code-attrs-start title = 'Esempio di create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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