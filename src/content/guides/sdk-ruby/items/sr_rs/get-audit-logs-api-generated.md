## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да | Тенант за који се читају ревизорски логови. |
| limit | integer | query | Не | Колико логова вратити. Максимум 10000, подразумевано 1000. |
| skip | integer | query | Не | Колико логова прескочити, за пагинацију. |
| order | string | query | Не | Смер сортирања по времену догађаја. Подразумевано DESC (најновији први). |
| after | integer | query | Не |  |
| before | integer | query | Не |  |
| username | string | query | Не | Вратити само догађаје које је извршио овај корисник. |
| ip | string | query | Не | Вратити само догађаје са ове IP адресе. |
| crudType | string | query | Не | Вратити само догађаје овог типа: c, r, u, d или login. |
| resourceName | string | query | Не | Вратити само догађаје за овај ресурс, нпр. User или Moderator. |
| targetId | string | query | Не | Вратити само догађаје чији погођени објекат има овај id. |
| target | string | query | Не | Претрага подниза без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл. |
| includeManagedTenants | boolean | query | Не | Вратити и догађаје из тенанта којима овај тенант управља. |

## Одговор

Враћа: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Пример

[inline-code-attrs-start title = 'get_audit_logs Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# постављање ауторизације
FastCommentsClient.configure do |config|
  # Конфигурисање API кључа: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментаришите следећу линију да бисте поставили префикс за API кључ, нпр. 'Bearer' (подразумевано nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Тенант за који се читају ревизорски логови.
opts = {
  limit: 56, # Integer | Колико логова вратити. Максимум 10000, подразумевано 1000.
  skip: 56, # Integer | Колико логова прескочити, за пагинацију.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Смер сортирања по времену догађаја. Подразумевано DESC (најновији први).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Вратити само догађаје које је извршио овај корисник.
  ip: 'ip_example', # String | Вратити само догађаје са ове IP адресе.
  crud_type: 'crud_type_example', # String | Вратити само догађаје овог типа: c, r, u, d или login.
  resource_name: 'resource_name_example', # String | Вратити само догађаје за овај ресурс, нпр. User или Moderator.
  target_id: 'target_id_example', # String | Вратити само догађаје чији погођени објекат има овај id.
  target: 'target_example', # String | Претрага подниза без разликовања великих и малих слова на ознаки погођеног објекта, нпр. корисничко име или имејл.
  include_managed_tenants: true # Boolean | Вратити и догађаје из тенанта којима овај тенант управља.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]