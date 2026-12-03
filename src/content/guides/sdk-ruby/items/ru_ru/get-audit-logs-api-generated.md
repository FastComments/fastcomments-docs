## Параметры

| Имя | Тип | Расположение | Обязательный | Описание |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Арендатор (tenant), для которого нужно прочитать журналы аудита. |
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

Возвращает: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# настройка авторизации
FastCommentsClient.configure do |config|
  # Настройка авторизации по API-ключу: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Раскомментируйте следующую строку, чтобы задать префикс для API-ключа, например 'Bearer' (по умолчанию nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Арендатор, для которого нужно прочитать журналы аудита.
opts = {
  limit: 56, # Integer | Сколько записей журнала вернуть. Максимум 10000, по умолчанию 1000.
  skip: 56, # Integer | Сколько записей пропустить, для постраничного вывода.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Направление сортировки по времени события. По умолчанию DESC (сначала новые).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Возвращать только события, выполненные этим именем пользователя.
  ip: 'ip_example', # String | Возвращать только события с этого IP-адреса.
  crud_type: 'crud_type_example', # String | Возвращать только события этого типа: c, r, u, d или login.
  resource_name: 'resource_name_example', # String | Возвращать только события для этого ресурса, например User или Moderator.
  target_id: 'target_id_example', # String | Возвращать только события, у которых затронутый объект имеет этот id.
  target: 'target_example', # String | Поиск подстроки без учёта регистра в метке затронутого объекта, например имя пользователя или email.
  include_managed_tenants: true # Boolean | Также возвращать события от арендаторов, которыми управляет этот арендатор.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]