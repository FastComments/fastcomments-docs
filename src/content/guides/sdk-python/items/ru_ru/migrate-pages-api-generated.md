Ставит в очередь пакетное задание, которое перемещает комментарии, страницы и связанные записи с одного urlId или домена на другой.
Миграция "urlId" соответствует только точному urlId. Миграция "domain" выполняет поиск и замену значения внутри каждого urlId и url.
Опрашивайте GET /api/v1/batch-jobs/{batchJobId}: после завершения задание содержит результаты по каждой миграции и undoId.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Ответ

Возвращает: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Пример

[inline-code-attrs-start title = 'Пример migrate_pages'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.migrate_api_pages_data import MigrateAPIPagesData
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно; по умолчанию используется https://fastcomments.com
# Список всех поддерживаемых параметров конфигурации см. в configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиент должен настроить параметры аутентификации и авторизации
# в соответствии с политикой безопасности API-сервера.
# Примеры для каждого метода аутентификации приведены ниже; используйте тот,
# который соответствует вашему сценарию.

# Настройка авторизации по API-ключу: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Раскомментируйте ниже, чтобы задать префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Используйте контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    migrate_api_pages_data = client.MigrateAPIPagesData() # MigrateAPIPagesData | 

    try:
        api_response = api_instance.migrate_pages(tenant_id, migrate_api_pages_data)
        print("The response of DefaultApi->migrate_pages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->migrate_pages: %s\n" % e)
[inline-code-end]