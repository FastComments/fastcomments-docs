## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| id | string | path | Да |  |

## Одговор

Враћа: [`GetPollVoteResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_poll_vote_response.py)

## Пример

[inline-code-attrs-start title = 'get_poll_vote пример'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_poll_vote_response import GetPollVoteResponse
from client.rest import ApiException
from pprint import pprint

# Дефинисање хоста је опционао и подразумевано је https://fastcomments.com
# Погледајте configuration.py за листу свих подржаних конфигурационих параметара.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клијент мора да конфигурише параметре аутентификације и ауторизације
# у складу са безбедносном политиком API сервера.
# Примери за сваки метод аутентификације су дати у наставку, користите пример
# који задовољава ваш случај употребе.

# Конфигурисање API кључа: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Откоментаришите испод да бисте подесили префикс (нпр. Bearer) за API кључ, ако је потребно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Унесите контекст са инстанцом API клијента
with client.ApiClient(configuration) as api_client:
    # Креирајте инстанцу API класе
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    id = 'id_example' # str | 

    try:
        api_response = api_instance.get_poll_vote(tenant_id, id)
        print("The response of DefaultApi->get_poll_vote:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_poll_vote: %s\n" % e)
[inline-code-end]