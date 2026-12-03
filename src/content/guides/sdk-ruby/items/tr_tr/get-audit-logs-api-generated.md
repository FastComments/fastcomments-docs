## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet | Denetim kayıtlarının okunacağı kiracı (tenant). |
| limit | integer | query | Hayır | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000. |
| skip | integer | query | Hayır | Sayfalama için kaç kaydın atlanacağı. |
| order | string | query | Hayır | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye). |
| after | integer | query | Hayır |  |
| before | integer | query | Hayır |  |
| username | string | query | Hayır | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndürür. |
| ip | string | query | Hayır | Yalnızca bu IP adresinden gelen olayları döndürür. |
| crudType | string | query | Hayır | Yalnızca bu türdeki olayları döndürür: c, r, u, d veya login. |
| resourceName | string | query | Hayır | Yalnızca bu kaynakla ilgili olayları döndürür, örn. User veya Moderator. |
| targetId | string | query | Hayır | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndürür. |
| target | string | query | Hayır | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta. |
| includeManagedTenants | boolean | query | Hayır | Bu kiracının yönettiği kiracılardan gelen olayları da döndürür. |

## Yanıt

Döndürür: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Örnek

[inline-code-attrs-start title = 'get_audit_logs Örneği'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# yetkilendirme kurulumu
FastCommentsClient.configure do |config|
  # API anahtarı yetkilendirmesini yapılandır: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API anahtarı için bir önek ayarlamak üzere aşağıdaki satırın yorumunu kaldırın, örn. 'Bearer' (varsayılan nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Denetim kayıtlarının okunacağı kiracı (tenant).
opts = {
  limit: 56, # Integer | Kaç kayıt döndürülecek. Maksimum 10000, varsayılan 1000.
  skip: 56, # Integer | Sayfalama için kaç kaydın atlanacağı.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Olay zamanına göre sıralama yönü. Varsayılan DESC (en yeniden eskiye).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Yalnızca bu kullanıcı adı tarafından gerçekleştirilen olayları döndürür.
  ip: 'ip_example', # String | Yalnızca bu IP adresinden gelen olayları döndürür.
  crud_type: 'crud_type_example', # String | Yalnızca bu türdeki olayları döndürür: c, r, u, d veya login.
  resource_name: 'resource_name_example', # String | Yalnızca bu kaynakla ilgili olayları döndürür, örn. User veya Moderator.
  target_id: 'target_id_example', # String | Yalnızca etkilenen nesnesi bu id'ye sahip olan olayları döndürür.
  target: 'target_example', # String | Etkilenen nesnenin etiketi üzerinde büyük/küçük harfe duyarsız alt dize eşleşmesi, örn. bir kullanıcı adı veya e-posta.
  include_managed_tenants: true # Boolean | Bu kiracının yönettiği kiracılardan gelen olayları da döndürür.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]