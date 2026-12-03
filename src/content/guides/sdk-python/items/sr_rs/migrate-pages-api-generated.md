Поставља пакетни посао (batch job) који премешта коментаре, странице и повезане записе са једног urlId или домена на други.
Миграције за "urlId" поклапају само тачан urlId. Миграције за "domain" траже/замењују вредност унутар сваког urlId и url.
Позовите GET /api/v1/batch-jobs/{batchJobId}: када је посао завршен, одговор садржи резултате по миграцији и undoId.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Одговор

Враћа: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/queue_page_migration_job_api_response.py)

## Пример

[inline-code-attrs-start title = 'migrate_pages Пример'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.migrate_api_pages_data import MigrateAPIPagesData
from client.models.queue_page_migration_job_api_response import QueuePageMigrationJobAPIResponse
from client.rest import ApiException
from pprint import pprint

# Дефинисање хоста је опционално и подразумевано је https://fastcomments.com
# Погледајте configuration.py за листу свих подржаних конфигурационих параметара.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клијент мора да конфигурише параметре аутентификације и ауторизације
# у складу са безбедносном политиком API сервера.
# Примери за сваки метод аутентификације су дати у наставку, користите пример
# који одговара вашем случају употребе.

# Конфигуриши API key ауторизацију: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Откоментаришите испод да подесите префикс (нпр. Bearer) за API key, ако је потребно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Унесите контекст са инстанцом API клијента
with client.ApiClient(configuration) as api_client:
    # Креирај инстанцу API класе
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