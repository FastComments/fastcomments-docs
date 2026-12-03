Партидните задачи на наемателя (импортиране, експортиране, миграции на страници...), най-новите първо.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само задачи от този тип, например migrate-pages. |
| status | string | query | Не | Само задачи с този статус: requested, running, success или failed. |
| skip | integer | query | Не | Колко задачи да бъдат пропуснати, за пагинация. |

## Отговор

Връща: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
opts = {
  type: 'type_example', # String | Само задачи от този тип, например migrate-pages.
  status: 'status_example', # String | Само задачи с този статус: requested, running, success или failed.
  skip: 56 # Integer | Колко задачи да бъдат пропуснати, за пагинация.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Грешка при извикване на DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]