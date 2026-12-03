为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口无需 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人工用户：在登录 FastComments 的状态下打开该链接，即可将账户绑定到该用户。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，账户受标准试用限制约束。

## 响应

返回：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## 示例

[inline-code-attrs-start title = 'create_agent_tenant 示例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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