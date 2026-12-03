Подрежда пакетна задача, която обръща всяка миграция от една задача migrate-pages, започвайки от най-новата. Налична е в продължение на 90 дни.
Записите, променени след миграцията, не се засягат, така че по-късна редакция никога не се презаписва.
Анкетирайте GET /api/v1/batch-jobs/{batchJobId} за броя на възстановените/пропуснатите записи.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| undoId | string | path | Да |  |

## Отговор

Връща: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за undo_page_migrations'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
undo_id = 'undo_id_example' # String | 

begin
  
  result = api_instance.undo_page_migrations(tenant_id, undo_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Грешка при извикване на DefaultApi->undo_page_migrations: #{e}"
end
[inline-code-end]