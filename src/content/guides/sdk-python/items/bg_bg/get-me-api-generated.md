Идентифицира използваните идентификационни данни: наетънтът, към който принадлежат, и, за OAuth токени, потребителят, който ги е авторизирал.
Интеграциите използват това, за да тестват връзка и да я етикетират.

## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Отговор

Връща: [`GetMeResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_me_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за get_me'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.models.get_me_response import GetMeResponse
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Виж configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиентът трябва да конфигурира параметрите за автентикация и авторизация
# в съответствие с политиката за сигурност на API сървъра.
# По-долу са предоставени примери за всеки метод на автентикация, използвай примера,
# който отговаря на твоя случай на употреба.

# Конфигуриране на API key авторизация: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Разкоментирай по-долу, за да настроиш префикс (напр. Bearer) за API key, ако е необходимо
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Влез в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създай инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | 

    try:
        api_response = api_instance.get_me(tenant_id)
        print("The response of DefaultApi->get_me:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_me: %s\n" % e)
[inline-code-end]