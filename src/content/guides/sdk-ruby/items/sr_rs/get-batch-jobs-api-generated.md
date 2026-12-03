Batch послови закупца (увози, извози, миграције страница...), од најновијих.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само послови овог типа, на пример migrate-pages. |
| status | string | query | Не | Само послови у овом статусу: requested, running, success или failed. |
| skip | integer | query | Не | Колико послова треба прескочити, за пагинацију. |

## Одговор

Враћа: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Пример

[inline-code-attrs-start title = 'get_batch_jobs Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# поставка ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментариши следећу линију да поставиш префикс за API key, нпр. 'Bearer' (подразумевано nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Само послови овог типа, на пример migrate-pages.
  status: 'status_example', # String | Само послови у овом статусу: requested, running, success или failed.
  skip: 56 # Integer | Колико послова треба прескочити, за пагинацију.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]