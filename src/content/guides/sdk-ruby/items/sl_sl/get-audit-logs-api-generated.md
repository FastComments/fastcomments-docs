## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da | Najemnik, za katerega želimo prebrati revizijske dnevnike. |
| limit | integer | query | Ne | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000. |
| skip | integer | query | Ne | Koliko dnevnikov preskočiti, za straničenje. |
| order | string | query | Ne | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej). |
| after | integer | query | Ne |  |
| before | integer | query | Ne |  |
| username | string | query | Ne | Vrni samo dogodke, ki jih je izvedel ta uporabniški račun. |
| ip | string | query | Ne | Vrni samo dogodke s tega IP naslova. |
| crudType | string | query | Ne | Vrni samo dogodke te vrste: c, r, u, d ali login. |
| resourceName | string | query | Ne | Vrni samo dogodke za ta vir, npr. User ali Moderator. |
| targetId | string | query | Ne | Vrni samo dogodke, kjer ima prizadeti objekt ta id. |
| target | string | query | Ne | Iskanje podniza neodvisno od velikosti črk v oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta. |
| includeManagedTenants | boolean | query | Ne | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja. |

## Odgovor

Vrne: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Primer

[inline-code-attrs-start title = 'Primer get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# nastavitev avtorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj avtorizacijo z API ključem: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Odkomentiraj naslednjo vrstico za nastavitev predpone API ključa, npr. 'Bearer' (privzeto nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | Najemnik, za katerega želimo prebrati revizijske dnevnike.
opts = {
  limit: 56, # Integer | Koliko dnevnikov vrniti. Največ 10000, privzeto 1000.
  skip: 56, # Integer | Koliko dnevnikov preskočiti, za straničenje.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Smer sortiranja po času dogodka. Privzeto DESC (najnovejši najprej).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Vrni samo dogodke, ki jih je izvedel ta uporabniški račun.
  ip: 'ip_example', # String | Vrni samo dogodke s tega IP naslova.
  crud_type: 'crud_type_example', # String | Vrni samo dogodke te vrste: c, r, u, d ali login.
  resource_name: 'resource_name_example', # String | Vrni samo dogodke za ta vir, npr. User ali Moderator.
  target_id: 'target_id_example', # String | Vrni samo dogodke, kjer ima prizadeti objekt ta id.
  target: 'target_example', # String | Iskanje podniza neodvisno od velikosti črk v oznaki prizadetega objekta, npr. uporabniško ime ali e-pošta.
  include_managed_tenants: true # Boolean | Vrni tudi dogodke iz najemnikov, ki jih ta najemnik upravlja.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]