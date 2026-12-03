## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit logovi. |
| limit | integer | query | Ne | Koliko logova da se vrati. Maksimum 10000, podrazumevano 1000. |
| skip | integer | query | Ne | Koliko logova da se preskoči, za paginaciju. |
| order | string | query | Ne | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrati samo događaje koje je izvršio ovaj username. |
| ip | string | query | Ne | Vrati samo događaje sa ove IP adrese. |
| crudType | string | query | Ne | Vrati samo događaje ovog tipa: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vrati samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vrati samo događaje čiji pogođeni objekat ima ovaj id. |
| target | string | query | Ne | Pretraga podstringa bez obzira na velika/mala slova po oznaci pogođenog objekta, npr. username ili email. |
| includeManagedTenants | boolean | query | Ne | Vrati i događaje iz tenanata koje ovaj tenant upravlja. |

## Odgovor

Vraća: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Primer

[inline-code-attrs-start title = 'get_audit_logs Primer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Tenant za koji se čitaju audit logovi.
opts = {
  limit: 56, # Integer | Koliko logova da se vrati. Maksimum 10000, podrazumevano 1000.
  skip: 56, # Integer | Koliko logova da se preskoči, za paginaciju.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Smer sortiranja po vremenu događaja. Podrazumevano DESC (prvo najnoviji).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Vrati samo događaje koje je izvršio ovaj username.
  ip: 'ip_example', # String | Vrati samo događaje sa ove IP adrese.
  crud_type: 'crud_type_example', # String | Vrati samo događaje ovog tipa: c, r, u, d ili login.
  resource_name: 'resource_name_example', # String | Vrati samo događaje za ovaj resurs, npr. User ili Moderator.
  target_id: 'target_id_example', # String | Vrati samo događaje čiji pogođeni objekat ima ovaj id.
  target: 'target_example', # String | Pretraga podstringa bez obzira na velika/mala slova po oznaci pogođenog objekta, npr. username ili email.
  include_managed_tenants: true # Boolean | Vrati i događaje iz tenanata koje ovaj tenant upravlja.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]