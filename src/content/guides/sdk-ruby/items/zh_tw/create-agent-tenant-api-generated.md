為 AI 代理程式建立新的試用帳戶，無需人工註冊。呼叫此 API 不需要 API 金鑰。

回應包含租戶 ID、一個可立即用於 REST API 與 MCP 伺服器的 API 金鑰，以及一個認領 URL。請將認領 URL 提供給您所服務的人員：在登入 FastComments 的狀態下開啟該 URL，即可將此帳戶綁定至該使用者。未認領的帳戶及其金鑰，將在建立後 72 小時內被刪除。在認領之前，該帳戶受標準試用限制約束。

## 回應

回傳：[`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## 範例

[inline-code-attrs-start title = 'create_agent_tenant 範例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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