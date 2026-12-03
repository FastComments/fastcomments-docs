## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |

## Одговор

Враћа: [`GetPollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_response.rb)

## Пример

[inline-code-attrs-start title = 'get_poll пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# поставка ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API кључ ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Одкоментариши следећу линију да би поставио префикс за API кључ, нпр. 'Bearer' (подразумевано nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 

begin
  
  result = api_instance.get_poll(tenant_id, comment_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_poll: #{e}"
end
[inline-code-end]