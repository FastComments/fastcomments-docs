Подписывает URL на событие комментариев (REST hook subscribe). Повторная подписка того же URL на то же
событие и домен возвращает существующую подписку. Доставки подписываются с помощью HMAC, см. руководство по вебхукам; устаревший заголовок `token` никогда не отправляется подпискам через API.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Ответ

Возвращает: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/create_webhook_response.py)

## Пример

[inline-code-attrs-start title = 'Пример create_webhook'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.create_webhook_params import CreateWebhookParams
from client.models.create_webhook_response import CreateWebhookResponse
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно, по умолчанию используется https://fastcomments.com
# Список всех поддерживаемых параметров конфигурации см. в configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиент должен настроить параметры аутентификации и авторизации
# в соответствии с политикой безопасности API-сервера.
# Примеры для каждого метода аутентификации приведены ниже; используйте тот,
# который соответствует вашему случаю.

# Настройка авторизации по API-ключу: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Раскомментируйте ниже, чтобы настроить префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Используйте контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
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