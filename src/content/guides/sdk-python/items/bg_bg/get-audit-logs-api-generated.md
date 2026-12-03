## Параметри

| Име | Тип | Местоположение | Задължителен | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Tenant-ът, за който да се прочетат одитните логове. |
| limit | integer | query | Не | Колко лога да се върнат. Максимум 10000, по подразбиране 1000. |
| skip | integer | query | Не | Колко лога да се пропуснат, за странициране. |
| order | string | query | Не | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Да се върнат само събития, извършени от този потребител. |
| ip | string | query | Не | Да се върнат само събития от този IP адрес. |
| crudType | string | query | Не | Да се върнат само събития от този тип: c, r, u, d или login. |
| resourceName | string | query | Не | Да се върнат само събития за този ресурс, напр. User или Moderator. |
| targetId | string | query | Не | Да се върнат само събития, чийто засегнат обект има този id. |
| target | string | query | Не | Сравнение без отчитане на главни/малки букви на подниз в етикета на засегнатия обект, напр. потребителско име или имейл. |
| includeManagedTenants | boolean | query | Не | Да се върнат също събития от tenants, които този tenant управлява. |

## Отговор

Връща: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Пример

[inline-code-attrs-start title = 'Пример за get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Дефинирането на хоста е по избор и по подразбиране е https://fastcomments.com
# Виж configuration.py за списък на всички поддържани конфигурационни параметри.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клиентът трябва да конфигурира параметрите за автентикация и авторизация
# в съответствие със политиката за сигурност на API сървъра.
# По-долу са дадени примери за всеки метод на автентикация, използвай
# примера, който отговаря на твоя случай.

# Конфигуриране на API key автентикация: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Разкоментирай по-долу, за да настроиш префикс (напр. Bearer) за API key, ако е нужно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Влез в контекст с инстанция на API клиента
with client.ApiClient(configuration) as api_client:
    # Създай инстанция на API класа
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Tenant-ът, за който да се прочетат одитните логове.
    limit = 56 # int | Колко лога да се върнат. Максимум 10000, по подразбиране 1000. (optional)
    skip = 56 # int | Колко лога да се пропуснат, за странициране. (optional)
    order = client.SORTDIR() # SORTDIR | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Да се върнат само събития, извършени от този потребител. (optional)
    ip = 'ip_example' # str | Да се върнат само събития от този IP адрес. (optional)
    crud_type = 'crud_type_example' # str | Да се върнат само събития от този тип: c, r, u, d или login. (optional)
    resource_name = 'resource_name_example' # str | Да се върнат само събития за този ресурс, напр. User или Moderator. (optional)
    target_id = 'target_id_example' # str | Да се върнат само събития, чийто засегнат обект има този id. (optional)
    target = 'target_example' # str | Сравнение без отчитане на главни/малки букви на подниз в етикета на засегнатия обект, напр. потребителско име или имейл. (optional)
    include_managed_tenants = True # bool | Да се върнат също събития от tenants, които този tenant управлява. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]