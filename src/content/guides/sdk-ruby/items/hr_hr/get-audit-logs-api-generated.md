## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Tenant za koji se čitaju audit zapisi. |
| limit | integer | query | Ne | Koliko zapisa vratiti. Maksimum 10000, zadano 1000. |
| skip | integer | query | Ne | Koliko zapisa preskočiti, za paginaciju. |
| order | string | query | Ne | Smjer sortiranja po vremenu događaja. Zadano DESC (najnoviji prvi). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrati samo događaje koje je izvršio ovaj korisnik. |
| ip | string | query | Ne | Vrati samo događaje s ove IP adrese. |
| crudType | string | query | Ne | Vrati samo događaje ovog tipa: c, r, u, d ili login. |
| resourceName | string | query | Ne | Vrati samo događaje za ovaj resurs, npr. User ili Moderator. |
| targetId | string | query | Ne | Vrati samo događaje čiji pogođeni objekt ima ovaj id. |
| target | string | query | Ne | Pretraga podniza bez obzira na velika/mala slova u oznaci pogođenog objekta, npr. korisničko ime ili email. |
| includeManagedTenants | boolean | query | Ne | Također vrati događaje iz tenanta koje ovaj tenant upravlja. |

## Odgovor

Vraća: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Primjer

[inline-code-attrs-start title = 'get_audit_logs Primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# postavljanje autorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj API ključ autorizaciju: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Otkomentiraj sljedeći redak za postavljanje prefiksa API ključa, npr. 'Bearer' (zadano nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Tenant za koji se čitaju audit zapisi.
opts = {
  limit: 56, # Integer | Koliko zapisa vratiti. Maksimum 10000, zadano 1000.
  skip: 56, # Integer | Koliko zapisa preskočiti, za paginaciju.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Smjer sortiranja po vremenu događaja. Zadano DESC (najnoviji prvi).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Vrati samo događaje koje je izvršio ovaj korisnik.
  ip: 'ip_example', # String | Vrati samo događaje s ove IP adrese.
  crud_type: 'crud_type_example', # String | Vrati samo događaje ovog tipa: c, r, u, d ili login.
  resource_name: 'resource_name_example', # String | Vrati samo događaje za ovaj resurs, npr. User ili Moderator.
  target_id: 'target_id_example', # String | Vrati samo događaje čiji pogođeni objekt ima ovaj id.
  target: 'target_example', # String | Pretraga podniza bez obzira na velika/mala slova u oznaci pogođenog objekta, npr. korisničko ime ili email.
  include_managed_tenants: true # Boolean | Također vrati događaje iz tenanta koje ovaj tenant upravlja.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]