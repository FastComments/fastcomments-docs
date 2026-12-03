Створює новий пробний обліковий запис для AI-агента без реєстрації людиною. Для виклику цього методу API-ключ не потрібен.

Відповідь містить ідентифікатор орендаря (tenant id), API-ключ, який одразу працює з REST API та MCP-сервером, а також URL для прив'язки облікового запису. Передайте цей URL людині, на яку ви працюєте: відкриття посилання під час входу в FastComments прив'язує обліковий запис до неї. Неприв'язані облікові записи та їхні ключі видаляються через 72 години після створення. До прив'язки обліковий запис має стандартні обмеження пробного періоду.

## Відповідь

Повертає: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Приклад

[inline-code-attrs-start title = 'Приклад create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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