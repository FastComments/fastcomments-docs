Пакетные задания тенанта (импорты, экспорты, миграции страниц...), сначала самые новые.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Нет | Только задания этого типа, например migrate-pages. |
| status | string | query | Нет | Только задания в этом статусе: requested, running, success или failed. |
| skip | integer | query | Нет | Сколько заданий пропустить, для пагинации. |

## Ответ

Возвращает: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# настройка авторизации
FastCommentsClient.configure do |config|
  # Настройка авторизации по API-ключу: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Раскомментируйте следующую строку, чтобы задать префикс для API-ключа, например 'Bearer' (по умолчанию nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Только задания этого типа, например migrate-pages.
  status: 'status_example', # String | Только задания в этом статусе: requested, running, success или failed.
  skip: 56 # Integer | Сколько заданий пропустить, для пагинации.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]