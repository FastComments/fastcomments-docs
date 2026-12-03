Статус, напредак и, када се заврши, резултат једног batch посла.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| id | string | path | Да |  |

## Одговор

Враћа: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_job_api_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за get_batch_job'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# постављање ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментариши следећу линију да поставиш префикс за API key, нпр. 'Bearer' (подразумевано nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
id = 'id_example' # String | 

begin
  
  result = api_instance.get_batch_job(tenant_id, id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_job: #{e}"
end
[inline-code-end]