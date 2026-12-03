Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita ninguna clave API para llamar a esto.

La respuesta contiene el id del tenant, una clave API que funciona de inmediato contra la API REST y el
servidor MCP, y una URL de reclamación. Entrega la URL de reclamación al humano para el que trabajas: al abrirla
con la sesión iniciada en FastComments, la cuenta queda adjunta a él. Las cuentas no reclamadas, y sus claves, se
eliminan 72 horas después de su creación. Hasta que se reclame, la cuenta tiene los límites estándar de prueba.

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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