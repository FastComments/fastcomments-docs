Креира нови пробни налог за AI агента без људске регистрације. Није потребан API кључ за позив овог позива.

Одговор садржи ID станара (tenant id), API кључ који одмах ради са REST API-јем и MCP сервером, и URL за преузимање налога (claim URL). Дајте URL за преузимање људском особи за коју радите: отварање тог URL-а док је пријављен на FastComments везује налог за њега. Непреузети налоги, као и њихови кључеви, бришу се 72 сата након креирања. Док се налог не преузме, он има стандардна пробна ограничења.

## Одговор

Враћа: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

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