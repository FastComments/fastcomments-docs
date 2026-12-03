Премахва анкета от нейния коментар, заедно с всички подадени гласове. Самият коментар остава непокътнат.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| commentId | string | path | Да |  |

## Отговор

Връща: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/api_empty_response.rb)

## Пример

[inline-code-attrs-start title = 'delete_poll Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# настройка на оторизация
FastCommentsClient.configure do |config|
  # Конфигуриране на оторизация с API ключ: api_key
  config.api_key['x-api-key'] = 'ВАШИЯТ API КЛЮЧ'
  # Разкоментирайте следния ред, за да зададете префикс за API ключа, напр. 'Bearer' (по подразбиране е nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 

begin
  
  result = api_instance.delete_poll(tenant_id, comment_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Грешка при извикване на DefaultApi->delete_poll: #{e}"
end
[inline-code-end]