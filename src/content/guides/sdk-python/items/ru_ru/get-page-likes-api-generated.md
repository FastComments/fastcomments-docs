Количество лайков для страницы, опционально с пользователями, которые её лайкнули.

## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| urlId | string | query | Да |  |
| includeUserInfo | string | query | Нет | "public" исключает пользователей с приватными профилями, "include-private" включает их. |

## Ответ

Возвращает: [`GetPageLikesAPIResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_page_likes_api_response.py)

## Пример

[inline-code-attrs-start title = 'Пример get_page_likes'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_page_likes_api_response import GetPageLikesAPIResponse
from client.models.page_react_include_user_info import PageReactIncludeUserInfo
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
# который соответствует вашему сценарию.

# Настройка авторизации по API-ключу: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Раскомментируйте ниже, чтобы настроить префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Используйте контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    url_id = 'url_id_example' # str | 
    include_user_info = client.PageReactIncludeUserInfo() # PageReactIncludeUserInfo | \"public\" исключает пользователей с приватными профилями, \"include-private\" включает их. (optional)

    try:
        api_response = api_instance.get_page_likes(tenant_id, url_id, include_user_info=include_user_info)
        print("The response of DefaultApi->get_page_likes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_page_likes: %s\n" % e)
[inline-code-end]