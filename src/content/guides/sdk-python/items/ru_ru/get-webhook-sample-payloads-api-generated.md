Последние комментарии в точно таком виде, в котором они доставляются вебхуками, для построения интеграций (например, пример данных для Zapier). Каждое событие доставляет один и тот же объект комментария, поэтому `event` должен быть только валидным.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Нет |  |
| limit | number | query | Нет |  |

## Ответ

Возвращает: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhook_sample_payloads_response.py)

## Пример

[inline-code-attrs-start title = 'Пример get_webhook_sample_payloads'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhookSamplePayloadsOptions
from client.models.get_webhook_sample_payloads_response import GetWebhookSamplePayloadsResponse
from client.models.webhook_event_name import WebhookEventName
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно, по умолчанию используется https://fastcomments.com
# Список всех поддерживаемых параметров конфигурации см. в configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиент должен настроить параметры аутентификации и авторизации
# в соответствии с политикой безопасности API-сервера.
# Примеры для каждого метода аутентификации приведены ниже — используйте тот,
# который соответствует вашему случаю.

# Настройка авторизации по API-ключу: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Раскомментируйте ниже, чтобы настроить префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Введите контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    event = client.WebhookEventName() # WebhookEventName |  (необязательно)
    limit = 3.4 # float |  (необязательно)

    try:
        api_response = api_instance.get_webhook_sample_payloads(tenant_id, GetWebhookSamplePayloadsOptions(event=event, limit=limit))
        print("The response of DefaultApi->get_webhook_sample_payloads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhook_sample_payloads: %s\n" % e)
[inline-code-end]