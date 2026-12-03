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
| targetId | string | query | Не | Да се върнат само събития, чийто засегнат обект има този идентификатор. |
| target | string | query | Не | Сравнение без отчитане на главни/малки букви по етикета на засегнатия обект, напр. потребителско име или имейл. |
| includeManagedTenants | boolean | query | Не | Да се върнат също събития от tenant-и, които този tenant управлява. |

## Отговор

Връща: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Пример

[inline-code-attrs-start title = 'Пример за get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# настройка на оторизация
FastCommentsClient.configure do |config|
  # Конфигуриране на оторизация с API ключ: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Разкоментирайте следния ред, за да зададете префикс за API ключа, напр. 'Bearer' (по подразбиране nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Tenant-ът, за който да се прочетат одитните логове.
opts = {
  limit: 56, # Integer | Колко лога да се върнат. Максимум 10000, по подразбиране 1000.
  skip: 56, # Integer | Колко лога да се пропуснат, за странициране.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Посока на сортиране по времето на събитието. По подразбиране DESC (първо най-новите).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Да се върнат само събития, извършени от този потребител.
  ip: 'ip_example', # String | Да се върнат само събития от този IP адрес.
  crud_type: 'crud_type_example', # String | Да се върнат само събития от този тип: c, r, u, d или login.
  resource_name: 'resource_name_example', # String | Да се върнат само събития за този ресурс, напр. User или Moderator.
  target_id: 'target_id_example', # String | Да се върнат само събития, чийто засегнат обект има този идентификатор.
  target: 'target_example', # String | Сравнение без отчитане на главни/малки букви по етикета на засегнатия обект, напр. потребителско име или имейл.
  include_managed_tenants: true # Boolean | Да се върнат също събития от tenant-и, които този tenant управлява.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]