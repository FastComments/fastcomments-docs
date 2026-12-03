Batch задачите на наемателя (импорти, експорти, миграции на страници...), най-новите първо.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| type | string | query | Не | Само задачи от този тип, например migrate-pages. |
| status | string | query | Не | Само задачи в този статус: requested, running, success или failed. |
| skip | integer | query | Не | Колко задачи да бъдат пропуснати, за пагинация. |

## Отговор

Връща: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_jobs_api_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за get_batch_jobs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetBatchJobsOptions
from client.models.get_batch_jobs_api_response import GetBatchJobsAPIResponse
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Вижте configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиентът трябва да конфигурира параметрите за автентикация и авторизация
# в съответствие със политиката за сигурност на API сървъра.
# По-долу са предоставени примери за всеки метод на автентикация, използвайте
# примера, който отговаря на вашия случай на употреба.

# Конфигуриране на API ключ авторизация: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Разкоментирайте по-долу, за да настроите префикс (напр. Bearer) за API ключ, ако е необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Въведете контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създайте инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    type = 'type_example' # str | Само задачи от този тип, например migrate-pages. (optional)
    status = 'status_example' # str | Само задачи в този статус: requested, running, success или failed. (optional)
    skip = 56 # int | Колко задачи да бъдат пропуснати, за пагинация. (optional)

    try:
        api_response = api_instance.get_batch_jobs(tenant_id, GetBatchJobsOptions(type=type, status=status, skip=skip))
        print("The response of DefaultApi->get_batch_jobs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_jobs: %s\n" % e)
[inline-code-end]