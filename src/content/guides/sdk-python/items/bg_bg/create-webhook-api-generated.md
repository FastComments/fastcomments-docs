Абонира URL за събитие при коментар (REST hook subscribe). Повторно абониране на същия URL за същото събитие и домейн връща съществуващия абонамент. Доставките са подписани с HMAC, вижте ръководството за webhooks; legacy `token` хедърът никога не се изпраща към API абонаменти.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_webhook_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за create_webhook'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_webhook_params import CreateWebhookParams
from client.models.create_webhook_response import CreateWebhookResponse
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Вижте configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиентът трябва да конфигурира параметрите за автентикация и авторизация
# в съответствие със политиката за сигурност на API сървъра.
# Примери за всеки метод на автентикация са предоставени по-долу, използвайте примера,
# който отговаря на вашия случай на употреба.

# Конфигуриране на API key автентикация: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Разкоментирайте по-долу, за да настроите префикс (напр. Bearer) за API key, ако е необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Влезте в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създайте инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    create_webhook_params = client.CreateWebhookParams() # CreateWebhookParams | 

    try:
        api_response = api_instance.create_webhook(tenant_id, create_webhook_params)
        print("The response of DefaultApi->create_webhook:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->create_webhook: %s\n" % e)
[inline-code-end]