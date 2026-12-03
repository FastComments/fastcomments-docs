Ставит в очередь пакетное задание, которое отменяет каждую миграцию из одного задания migrate-pages, начиная с самых новых. Доступно в течение 90 дней.
Записи, изменённые после миграции, не затрагиваются, поэтому более позднее редактирование никогда не будет перезаписано.
Опрашивайте GET /api/v1/batch-jobs/{batchJobId} для получения счётчиков восстановленных/пропущенных записей.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| undoId | string | path | Да |  |

## Ответ

Возвращает: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример undo_page_migrations'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
undo_id = 'undo_id_example' # String | 

begin
  
  result = api_instance.undo_page_migrations(tenant_id, undo_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->undo_page_migrations: #{e}"
end
[inline-code-end]