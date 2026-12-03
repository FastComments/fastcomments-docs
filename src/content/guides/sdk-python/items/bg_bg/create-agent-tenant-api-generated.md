Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикване на това.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и MCP сървъра, и claim URL. Дайте claim URL на човека, за когото работите: отварянето му, докато сте влезли във FastComments, прикачва акаунта към него. Непотъвърдени акаунти и техните ключове се изтриват 72 часа след създаването. До потвърждаване акаунтът има стандартните пробни ограничения.

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## Пример

[inline-code-attrs-start title = 'create_agent_tenant Пример'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_agent_tenant_body import CreateAgentTenantBody
from client.models.create_agent_tenant_response import CreateAgentTenantResponse
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хост е по избор и по подразбиране е https://fastcomments.com
# Виж configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Влезте в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създайте инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    create_agent_tenant_body = client.CreateAgentTenantBody() # CreateAgentTenantBody | 

    try:
        api_response = api_instance.create_agent_tenant(create_agent_tenant_body)
        print("The response of DefaultApi->create_agent_tenant:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_agent_tenant: %s\n" % e)
[inline-code-end]