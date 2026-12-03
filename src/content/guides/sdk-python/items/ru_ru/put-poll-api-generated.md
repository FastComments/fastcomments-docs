Прикрепляет опрос к комментарию или задаёт полное состояние уже существующего у него опроса.

Варианты сопоставляются по id: вариант, отправленный с id существующего варианта, сохраняет свои голоса (и получает новую метку и позицию), вариант без id добавляется, а существующие варианты, отсутствующие в списке, удаляются вместе с отданными за них голосами.

Если на опросе с голосами не оставить ни одного существующего id варианта, все они будут удалены, поэтому в таком случае требуется replaceVotes=true.

## Параметры

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |
| replaceVotes | boolean | query | No |  |

## Ответ

Возвращает: [`SavePollResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/save_poll_response.py)

## Пример

[inline-code-attrs-start title = 'Пример put_poll'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.comment_poll_put_input import CommentPollPutInput
from client.models.save_poll_response import SavePollResponse
from client.rest import ApiException
from pprint import pprint

# Определение хоста необязательно; по умолчанию используется https://fastcomments.com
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

# Раскомментируйте ниже, чтобы задать префикс (например, Bearer) для API-ключа, если необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Используйте контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 
    comment_id = 'comment_id_example' # str | 
    comment_poll_put_input = client.CommentPollPutInput() # CommentPollPutInput | 
    replace_votes = True # bool |  (необязательно)

    try:
        api_response = api_instance.put_poll(tenant_id, comment_id, comment_poll_put_input, replace_votes=replace_votes)
        print("The response of DefaultApi->put_poll:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->put_poll: %s\n" % e)
[inline-code-end]