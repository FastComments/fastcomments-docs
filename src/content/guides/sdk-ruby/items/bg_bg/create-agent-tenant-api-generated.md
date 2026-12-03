Създава нов пробен акаунт за AI агент без човешка регистрация. Не е необходим API ключ за извикването.

Отговорът съдържа tenant id, API ключ, който работи веднага срещу REST API и MCP сървъра, и claim URL. Дайте claim URL на човека, за когото работите: като го отвори, докато е влязъл в FastComments, акаунтът се прикачва към него. Непоисканите акаунти и техните ключове се изтриват 72 часа след създаването. Докато не бъде поискан, акаунтът има стандартните пробни ограничения.

## Отговор

Връща: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Пример

[inline-code-attrs-start title = 'create_agent_tenant Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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