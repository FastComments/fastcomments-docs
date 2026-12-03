## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | path | Да |  |
| commentId | string | path | Да |  |
| urlId | string | query | Не |  |
| broadcastId | string | query | Не |  |
| sso | string | query | Не |  |

## Отговор

Връща: [`VotePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/vote_poll_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за vote_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.public_api import VotePollOptions
from client.models.vote_poll_body import VotePollBody
from client.models.vote_poll_response import VotePollResponse
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Вижте configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)


# Влезте в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създайте инстанция на API класа
    api_instance = client.PublicApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    vote_poll_body = client.VotePollBody() # VotePollBody | 
    url_id = 'url_id_example' # str |  (по избор)
    broadcast_id = 'broadcast_id_example' # str |  (по избор)
    sso = 'sso_example' # str |  (по избор)

    try:
        api_response = api_instance.vote_poll(tenant_id, comment_id, vote_poll_body, VotePollOptions(url_id=url_id, broadcast_id=broadcast_id, sso=sso))
        print("The response of PublicApi->vote_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PublicApi->vote_poll: %s\n" % e)
[inline-code-end]