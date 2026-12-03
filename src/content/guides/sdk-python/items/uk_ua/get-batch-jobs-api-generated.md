Пакетні завдання тенанта (імпорти, експорти, міграції сторінок...), від найновіших до найстаріших.

## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| type | string | query | Ні | Лише завдання цього типу, наприклад migrate-pages. |
| status | string | query | Ні | Лише завдання з цим статусом: requested, running, success або failed. |
| skip | integer | query | Ні | Скільки завдань пропустити, для посторінкового перегляду. |

## Відповідь

Повертає: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Приклад

[inline-code-attrs-start title = 'Приклад get_batch_jobs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Визначення хоста є необов'язковим і за замовчуванням використовує https://fastcomments.com
# Дивіться configuration.py для списку всіх підтримуваних параметрів конфігурації.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клієнт має налаштувати параметри автентифікації та авторизації
# відповідно до політики безпеки API-сервера.
# Приклади для кожного методу автентифікації наведено нижче, використайте той,
# який відповідає вашому випадку використання.

# Налаштування авторизації за API-ключем: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Розкоментуйте нижче, щоб налаштувати префікс (наприклад, Bearer) для API-ключа, за потреби
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Введіть контекст з екземпляром API-клієнта
with client.ApiClient(configuration) as api_client:
    # Створіть екземпляр класу API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Лише завдання цього типу, наприклад migrate-pages. (optional)
    status = 'status_example' # str | Лише завдання з цим статусом: requested, running, success або failed. (optional)
    skip = 56 # int | Скільки завдань пропустити, для посторінкового перегляду. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]