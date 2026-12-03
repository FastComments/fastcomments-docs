Изброява уебкуците, конфигурирани за наемателя (tenant) – както редовете, управлявани от таблото, така и API абонаментите.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Не |  |
| domain | string | query | Не |  |
| source | string | query | Не |  |
| skip | number | query | Не |  |

## Отговор

Връща: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhooks_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за get_webhooks'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhooksOptions
from client.models.get_webhooks_response import GetWebhooksResponse
from client.models.webhook_event_name import WebhookEventName
from client.models.webhook_source import WebhookSource
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Виж configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиентът трябва да конфигурира параметрите за автентикация и авторизация
# в съответствие със политиката за сигурност на API сървъра.
# По-долу са предоставени примери за всеки метод на автентикация – използвай
# примера, който отговаря на твоя случай на употреба.

# Конфигуриране на API ключ авторизация: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Разкоментирай по-долу, за да настроиш префикс (напр. Bearer) за API ключ, ако е необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Влез в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създай инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (по избор)
    domain = 'domain_example' # str |  (по избор)
    source = client.WebhookSource() # WebhookSource |  (по избор)
    skip = 3.4 # float |  (по избор)

    try:
        api_response = api_instance.get_webhooks(tenant_id, GetWebhooksOptions(event=event, domain=domain, source=source, skip=skip))
        print("The response of DefaultApi->get_webhooks:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhooks: %s\n" % e)
[inline-code-end]