## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| commentId | string | path | Да |  |
| urlId | string | query | Нет |  |
| broadcastId | string | query | Нет |  |
| sso | string | query | Нет |  |

## Ответ

Возвращает: [`VotePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/vote_poll_response.py)

## Пример

[inline-code-attrs-start title = 'Пример vote_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import VotePollOptions
from client.models.vote_poll_body import VotePollBody
from client.models.vote_poll_response import VotePollResponse
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно и по умолчанию используется https://fastcomments.com
# Список всех поддерживаемых параметров конфигурации см. в configuration.py.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Войдите в контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    vote_poll_body = client.VotePollBody() # VotePollBody | 
    url_id = 'url_id_example' # str |  (необязательно)
    broadcast_id = 'broadcast_id_example' # str |  (необязательно)
    sso = 'sso_example' # str |  (необязательно)

    try:
        api_response = api_instance.vote_poll(tenant_id, comment_id, vote_poll_body, VotePollOptions(url_id=url_id, broadcast_id=broadcast_id, sso=sso))
        print("The response of PublicApi->vote_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->vote_poll: %s\n" % e)
[inline-code-end]