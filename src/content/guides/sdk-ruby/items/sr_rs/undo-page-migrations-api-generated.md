Покреће пакетни посао који обрће сваку миграцију из једног migrate-pages посла, од најновије. Доступно 90 дана.
Записи промењени од миграције остају нетакнути, тако да каснија измена никада неће бити преписана.
Питајте GET /api/v1/batch-jobs/{batchJobId} за бројеве враћених/прескочених ставки.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| undoId | string | path | Да |  |

## Одговор

Враћа: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Пример

[inline-code-attrs-start title = 'undo_page_migrations пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# поставка ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Одкоментариши следећу линију да поставиш префикс за API key, нпр. 'Bearer' (подразумевано nil)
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