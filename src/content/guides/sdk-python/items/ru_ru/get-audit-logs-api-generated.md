## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Арендатор, для которого нужно прочитать журналы аудита. |
| limit | integer | query | Нет | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. |
| skip | integer | query | Нет | Сколько записей пропустить, для постраничного вывода. |
| order | string | query | Нет | Направление сортировки по времени события. По умолчанию DESC (сначала новые). |
| after | integer | query | Нет |  |
| before | integer | query | Нет |  |
| username | string | query | Нет | Возвращать только события, выполненные этим именем пользователя. |
| ip | string | query | Нет | Возвращать только события с этого IP-адреса. |
| crudType | string | query | Нет | Возвращать только события этого типа: c, r, u, d или login. |
| resourceName | string | query | Нет | Возвращать только события для этого ресурса, например User или Moderator. |
| targetId | string | query | Нет | Возвращать только события, у которых затронутый объект имеет этот id. |
| target | string | query | Нет | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. |
| includeManagedTenants | boolean | query | Нет | Также возвращать события от арендаторов, которыми управляет этот арендатор. |

## Ответ

Возвращает: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Пример

[inline-code-attrs-start title = 'Пример get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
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

# При необходимости раскомментируйте строку ниже, чтобы задать префикс (например Bearer) для API-ключа
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Войдите в контекст с экземпляром API-клиента
with client.ApiClient(configuration) as api_client:
    # Создайте экземпляр класса API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Арендатор, для которого нужно прочитать журналы аудита.
    limit = 56 # int | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000. (optional)
    skip = 56 # int | Сколько записей пропустить, для постраничного вывода. (optional)
    order = client.SORTDIR() # SORTDIR | Направление сортировки по времени события. По умолчанию DESC (сначала новые). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Возвращать только события, выполненные этим именем пользователя. (optional)
    ip = 'ip_example' # str | Возвращать только события с этого IP-адреса. (optional)
    crud_type = 'crud_type_example' # str | Возвращать только события этого типа: c, r, u, d или login. (optional)
    resource_name = 'resource_name_example' # str | Возвращать только события для этого ресурса, например User или Moderator. (optional)
    target_id = 'target_id_example' # str | Возвращать только события, у которых затронутый объект имеет этот id. (optional)
    target = 'target_example' # str | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email. (optional)
    include_managed_tenants = True # bool | Также возвращать события от арендаторов, которыми управляет этот арендатор. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]