Создаёт новую пробную учётную запись для ИИ-агента без участия человека. Для вызова не требуется API-ключ.

Ответ содержит идентификатор тенанта, API-ключ, который сразу работает с REST API и MCP-сервером, а также URL для подтверждения (claim URL). Передайте этот URL человеку, для которого вы работаете: открыв его, будучи залогиненным в FastComments, он привяжет учётную запись к себе. Неподтверждённые учётные записи и их ключи удаляются через 72 часа после создания. До подтверждения на учётную запись действуют стандартные ограничения пробного периода.

## Ответ

Возвращает: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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