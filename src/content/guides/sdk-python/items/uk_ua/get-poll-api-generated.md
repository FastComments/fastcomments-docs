## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так |  |
| commentId | string | path | Так |  |

## Відповідь

Повертає: [`GetPollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_response.py)

## Приклад

[inline-code-attrs-start title = 'Приклад get_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_poll_response import GetPollResponse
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

# Налаштування авторизації за допомогою API-ключа: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Розкоментуйте нижче, щоб налаштувати префікс (наприклад, Bearer) для API-ключа, якщо потрібно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Використовуйте контекст з екземпляром API-клієнта
with client.ApiClient(configuration) as api_client:
    # Створіть екземпляр класу API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 

    try:
        api_response = api_instance.get_poll(tenant_id, comment_id)
        print("The response of DefaultApi->get_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll: %s\n" % e)
[inline-code-end]