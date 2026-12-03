## Параметри

| Назва | Тип | Розташування | Обов'язковий | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Так | Орендар, для якого зчитувати журнали аудиту. |
| limit | integer | query | Ні | Скільки записів журналу повернути. Максимум 10000, за замовчуванням 1000. |
| skip | integer | query | Ні | Скільки записів пропустити, для посторінкового перегляду. |
| order | string | query | Ні | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші). |
| after | integer | query | Ні |  |
| before | integer | query | Ні |  |
| username | string | query | Ні | Повертати лише події, виконані цим іменем користувача. |
| ip | string | query | Ні | Повертати лише події з цієї IP-адреси. |
| crudType | string | query | Ні | Повертати лише події цього типу: c, r, u, d або login. |
| resourceName | string | query | Ні | Повертати лише події для цього ресурсу, напр. User або Moderator. |
| targetId | string | query | Ні | Повертати лише події, об'єкт яких має цей id. |
| target | string | query | Ні | Пошук підрядка без урахування регістру в мітці об'єкта, напр. ім'я користувача або email. |
| includeManagedTenants | boolean | query | Ні | Також повертати події з орендарів, якими керує цей орендар. |

## Відповідь

Повертає: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Приклад

[inline-code-attrs-start title = 'Приклад get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# налаштування авторизації
FastCommentsClient.configure do |config|
  # Налаштування авторизації за API-ключем: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Розкоментуйте наступний рядок, щоб встановити префікс для API-ключа, напр. 'Bearer' (за замовчуванням nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Орендар, для якого зчитувати журнали аудиту.
opts = {
  limit: 56, # Integer | Скільки записів журналу повернути. Максимум 10000, за замовчуванням 1000.
  skip: 56, # Integer | Скільки записів пропустити, для посторінкового перегляду.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Напрямок сортування за часом події. За замовчуванням DESC (спочатку новіші).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Повертати лише події, виконані цим іменем користувача.
  ip: 'ip_example', # String | Повертати лише події з цієї IP-адреси.
  crud_type: 'crud_type_example', # String | Повертати лише події цього типу: c, r, u, d або login.
  resource_name: 'resource_name_example', # String | Повертати лише події для цього ресурсу, напр. User або Moderator.
  target_id: 'target_id_example', # String | Повертати лише події, об'єкт яких має цей id.
  target: 'target_example', # String | Пошук підрядка без урахування регістру в мітці об'єкта, напр. ім'я користувача або email.
  include_managed_tenants: true # Boolean | Також повертати події з орендарів, якими керує цей орендар.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]