Ustvari nov poskusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in
MCP strežniku, ter URL za prevzem računa. URL za prevzem dajte človeku, za katerega delate: če ga odprete,
medtem ko ste prijavljeni v FastComments, se račun poveže z njim. Neprevzeti računi in njihovi ključi
se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve poskusnega obdobja.

## Odgovor

Vrne: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Primer

[inline-code-attrs-start title = 'Primer create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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