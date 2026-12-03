## Параметри

| Назва | Тип | Розташування | Обов'язково | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так | Орендар, для якого читати журнали аудиту. |
| limit | integer | query | Ні | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000. |
| skip | integer | query | Ні | Скільки записів журналу пропустити, для посторінкового перегляду. |
| order | string | query | Ні | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). |
| after | integer | query | Ні |  |
| before | integer | query | Ні |  |
| username | string | query | Ні | Повертати лише події, виконані цим іменем користувача. |
| ip | string | query | Ні | Повертати лише події з цієї IP-адреси. |
| crudType | string | query | Ні | Повертати лише події цього типу: c, r, u, d або login. |
| resourceName | string | query | Ні | Повертати лише події для цього ресурсу, напр. User або Moderator. |
| targetId | string | query | Ні | Повертати лише події, об'єкт впливу яких має цей id. |
| target | string | query | Ні | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. |
| includeManagedTenants | boolean | query | Ні | Також повертати події з орендарів, якими керує цей орендар. |

## Відповідь

Повертає: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-python/blob/main/client/models/get_audit_logs_response.py)

## Приклад

[inline-code-attrs-start title = 'Приклад get_audit_logs'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import client
from client.api.default_api import GetAuditLogsOptions
from client.models.get_audit_logs_response import GetAuditLogsResponse
from client.models.sortdir import SORTDIR
from client.rest import ApiException
from pprint import pprint

# Визначення хоста є необов'язковим і за замовчуванням дорівнює https://fastcomments.com
# Дивіться configuration.py для списку всіх підтримуваних параметрів конфігурації.
configuration = client.Configuration(
    host = "https://fastcomments.com"
)

# Клієнт має налаштувати параметри автентифікації та авторизації
# відповідно до політики безпеки API-сервера.
# Приклади для кожного методу автентифікації наведено нижче, використайте той,
# який відповідає вашому випадку використання.

# Налаштування авторизації за API-ключем: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Розкоментуйте нижче, щоб налаштувати префікс (напр. Bearer) для API-ключа, якщо потрібно
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Введіть контекст з екземпляром API-клієнта
with client.ApiClient(configuration) as api_client:
    # Створіть екземпляр класу API
    api_instance = client.DefaultApi(api_client)
    tenant_id = 'tenant_id_example' # str | Орендар, для якого читати журнали аудиту.
    limit = 56 # int | Скільки записів журналу повертати. Максимум 10000, за замовчуванням 1000. (optional)
    skip = 56 # int | Скільки записів журналу пропустити, для посторінкового перегляду. (optional)
    order = client.SORTDIR() # SORTDIR | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). (optional)
    after = 56 # int |  (optional)
    before = 56 # int |  (optional)
    username = 'username_example' # str | Повертати лише події, виконані цим іменем користувача. (optional)
    ip = 'ip_example' # str | Повертати лише події з цієї IP-адреси. (optional)
    crud_type = 'crud_type_example' # str | Повертати лише події цього типу: c, r, u, d або login. (optional)
    resource_name = 'resource_name_example' # str | Повертати лише події для цього ресурсу, напр. User або Moderator. (optional)
    target_id = 'target_id_example' # str | Повертати лише події, об'єкт впливу яких має цей id. (optional)
    target = 'target_example' # str | Пошук підрядка без урахування регістру в мітці об'єкта впливу, напр. ім'я користувача або email. (optional)
    include_managed_tenants = True # bool | Також повертати події з орендарів, якими керує цей орендар. (optional)

    try:
        api_response = api_instance.get_audit_logs(tenant_id, GetAuditLogsOptions(limit=limit, skip=skip, order=order, after=after, before=before, username=username, ip=ip, crud_type=crud_type, resource_name=resource_name, target_id=target_id, target=target, include_managed_tenants=include_managed_tenants))
        print("The response of DefaultApi->get_audit_logs:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DefaultApi->get_audit_logs: %s\n" % e)
[inline-code-end]