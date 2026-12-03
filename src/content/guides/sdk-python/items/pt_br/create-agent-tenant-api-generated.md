Cria uma nova conta de teste para um agente de IA sem cadastro humano. Não é necessária uma chave de API para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente na REST API e no
servidor MCP, e uma URL de reivindicação (claim URL). Entregue a URL de reivindicação à pessoa para quem você está trabalhando: ao abri-la
estando autenticado no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são
excluídas 72 horas após a criação. Até ser reivindicada, a conta possui os limites padrão de teste.

## Resposta

Retorna: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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