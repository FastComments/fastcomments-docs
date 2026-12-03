Идентифицирует используемые учётные данные: арендатора, которому они принадлежат, и, в случае OAuth-токенов, пользователя, который их авторизовал.
Интеграции используют это для проверки соединения и его маркировки.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Ответ

Возвращает: [`GetMeResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_me_response.py)

## Пример

[inline-code-attrs-start title = 'Пример get_me'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_me_response import GetMeResponse
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно, по умолчанию используется https://fastcomments.com
# Список всех поддерживаемых параметров конфигурации см. в configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиент должен настроить параметры аутентификации и авторизации
# в соответствии с политикой безопасности API-сервера.
# Ниже приведены примеры для каждого метода аутентификации — используйте тот,
# который соответствует вашему сценарию.

# Настройка авторизации по API-ключу: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Раскомментируйте ниже, чтобы настроить префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Войдите в контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 

    try:
        api_response = api_instance.get_me(tenant_id)
        print("The response of DefaultApi->get_me:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_me: %s\n" % e)
[inline-code-end]