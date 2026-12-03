Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Für den Aufruf wird kein API-Schlüssel benötigt.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den MCP-Server funktioniert, sowie eine Claim-URL. Geben Sie die Claim-URL der Person weiter, für die Sie arbeiten: Wenn sie diese geöffnet aufruft, während sie bei FastComments angemeldet ist, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden 72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten die Standard-Testlimits für das Konto.

## Antwort

Gibt zurück: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Beispiel

[inline-code-attrs-start title = 'create_agent_tenant Beispiel'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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