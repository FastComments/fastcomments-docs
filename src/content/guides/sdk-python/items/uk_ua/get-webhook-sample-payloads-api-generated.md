Нещодавні коментарі точно в тому вигляді, який використовують доставки вебхуків, для створення інтеграцій (наприклад, зразки даних для
Zapier). Кожна подія доставляє той самий об'єкт коментаря, тому `event` має бути лише валідним.

## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| event | string | query | Ні |  |
| limit | number | query | Ні |  |

## Відповідь

Повертає: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_webhook_sample_payloads_response.py)

## Приклад

[inline-code-attrs-start title = 'Приклад get_webhook_sample_payloads'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetWebhookSamplePayloadsOptions
from client.models.get_webhook_sample_payloads_response import GetWebhookSamplePayloadsResponse
from client.models.webhook_event_name import WebhookEventName
from client.rest import ApiException
from pprint import pprint

# Визначення хоста є необов'язковим і за замовчуванням дорівнює https://fastcomments.com
# Дивіться configuration.py для списку всіх підтримуваних параметрів конфігурації.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клієнт має налаштувати параметри автентифікації та авторизації
# відповідно до політики безпеки API-сервера.
# Приклади для кожного методу автентифікації наведено нижче, використовуйте той,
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
    event = client.WebhookEventName() # WebhookEventName |  (необов'язково)
    limit = 3.4 # float |  (необов'язково)

    try:
        api_response = api_instance.get_webhook_sample_payloads(tenant_id, GetWebhookSamplePayloadsOptions(event=event, limit=limit))
        print("The response of DefaultApi->get_webhook_sample_payloads:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_webhook_sample_payloads: %s\n" % e)
[inline-code-end]