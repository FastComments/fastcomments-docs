為 AI 代理建立新的試用帳戶，無需人工註冊。呼叫此 API 不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將該認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該連結，即可將此帳戶綁定至該使用者。未認領的帳戶及其金鑰，將在建立後 72 小時被刪除。在認領之前，該帳戶受標準試用限制約束。

## 回應

回傳：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_agent_tenant_response.py)

## 範例

[inline-code-attrs-start title = 'create_agent_tenant 範例'; type = 'python'; isFunctional = false; inline-code-attrs-end]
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