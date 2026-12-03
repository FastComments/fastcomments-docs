为 AI 代理创建一个新的试用账户，无需人工注册。调用此接口无需 API 密钥。

响应中包含租户 ID、一个可立即用于 REST API 和 MCP 服务器的 API 密钥，以及一个认领 URL。请将认领 URL 提供给您所服务的人类用户：在登录 FastComments 的状态下打开该链接，即可将该账户绑定到其名下。未认领的账户及其密钥将在创建 72 小时后被删除。在认领之前，该账户受标准试用限制。

## 响应

返回：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## 示例

[inline-code-attrs-start title = 'create_agent_tenant 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::DefaultApi.new
create_agent_tenant_body = FastCommentsClient::CreateAgentTenantBody.new # CreateAgentTenantBody | 

begin
  
  result = api_instance.create_agent_tenant(create_agent_tenant_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_agent_tenant: #{e}"
end
[inline-code-end]