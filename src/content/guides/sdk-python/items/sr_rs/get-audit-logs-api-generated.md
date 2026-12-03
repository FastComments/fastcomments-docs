## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Тенант за који се читају ревизијски логови. |
| limit | integer | query | Не | Колико логова вратити. Максимум 10000, подразумевано 1000. |
| skip | integer | query | Не | Колико логова прескочити, за пагинацију. |
| order | string | query | Не | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Вратити само догађаје које је извршио овај корисник. |
| ip | string | query | Не | Вратити само догађаје са ове IP адресе. |
| crudType | string | query | Не | Вратити само догађаје овог типа: c, r, u, d или login. |
| resourceName | string | query | Не | Вратити само догађаје за овај ресурс, нпр. User или Moderator. |
| targetId | string | query | Не | Вратити само догађаје чији погођени објекат има овај id. |
| target | string | query | Не | Претрага подниза без разликовања великих и малих слова по ознаци погођеног објекта, нпр. корисничко име или имејл. |
| includeManagedTenants | boolean | query | Не | Вратити и догађаје из тенаната којима овај тенант управља. |

## Одговор

Враћа: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Пример

[inline-code-attrs-start title = 'get_audit_logs Пример'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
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
# који одговара вашем случају употребе.

# Конфигурисање API кључ ауторизације: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Одкоментаришите испод да подесите префикс (нпр. Bearer) за API кључ, ако је потребно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Унесите контекст са инстанцом API клијента
with client.ApiClient(configuration) as api_client:
    # Креирајте инстанцу API класе
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Тенант за који се читају ревизијски логови.
    limit = 56 # int | Колико логова вратити. Максимум 10000, подразумевано 1000. (optional)
    skip = 56 # int | Колико логова прескочити, за пагинацију. (optional)
    order = client.SORTDIR() # SORTDIR | Смер сортирања по времену догађаја. Подразумевано DESC (најновији прво). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Вратити само догађаје које је извршио овај корисник. (optional)
    ip = 'ip_example' # str | Вратити само догађаје са ове IP адресе. (optional)
    crud_type = 'crud_type_example' # str | Вратити само догађаје овог типа: c, r, u, d или login. (optional)
    resource_name = 'resource_name_example' # str | Вратити само догађаје за овај ресурс, нпр. User или Moderator. (optional)
    target_id = 'target_id_example' # str | Вратити само догађаје чији погођени објекат има овај id. (optional)
    target = 'target_example' # str | Претрага подниза без разликовања великих и малих слова по ознаци погођеног објекта, нпр. корисничко име или имејл. (optional)
    include_managed_tenants = True # bool | Вратити и догађаје из тенаната којима овај тенант управља. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]