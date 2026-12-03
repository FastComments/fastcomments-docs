Статус, напредък и, след приключване, резултатът от една пакетна задача.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| id | string | path | Да |  |

## Отговор

Връща: [`GetBatchJobAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_batch_job_api_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за get_batch_job'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_batch_job_api_response import GetBatchJobAPIResponse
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

# Използвайте контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създайте инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.get_batch_job(tenant_id, id)
        print("The response of DefaultApi->get_batch_job:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_batch_job: %s\n" % e)
[inline-code-end]