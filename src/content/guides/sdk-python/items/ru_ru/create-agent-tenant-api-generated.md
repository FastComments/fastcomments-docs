Создаёт новую пробную учётную запись для ИИ-агента без участия человека. Для вызова не требуется API-ключ.

Ответ содержит идентификатор тенанта, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для привязки (claim URL). Передайте этот URL человеку, для которого вы работаете: открыв его, будучи залогиненным в FastComments, он привяжет учётную запись к себе. Непривязанные учётные записи и их ключи удаляются через 72 часа после создания. До привязки на учётную запись действуют стандартные ограничения пробного периода.

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Пример

[inline-code-attrs-start title = 'Пример create_agent_tenant'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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