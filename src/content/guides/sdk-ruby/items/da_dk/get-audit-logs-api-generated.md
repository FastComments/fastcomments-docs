## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja | Den tenant, der skal læses auditlogs for. |
| limit | integer | query | Nej | Hvor mange logs der skal returneres. Maks. 10000, standard er 1000. |
| skip | integer | query | Nej | Hvor mange logs der skal springes over, til sideinddeling. |
| order | string | query | Nej | Sorteringsretning på hændelsestidspunktet. Standard er DESC (nyeste først). |
| after | integer | query | Nej |  |
| before | integer | query | Nej |  |
| username | string | query | Nej | Returner kun hændelser udført af dette brugernavn. |
| ip | string | query | Nej | Returner kun hændelser fra denne IP-adresse. |
| crudType | string | query | Nej | Returner kun hændelser af denne type: c, r, u, d eller login. |
| resourceName | string | query | Nej | Returner kun hændelser for denne ressource, f.eks. User eller Moderator. |
| targetId | string | query | Nej | Returner kun hændelser, hvis berørte objekt har dette id. |
| target | string | query | Nej | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail. |
| includeManagedTenants | boolean | query | Nej | Returner også hændelser fra tenants, som denne tenant administrerer. |

## Svar

Returnerer: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Eksempel

[inline-code-attrs-start title = 'get_audit_logs Eksempel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | Den tenant, der skal læses auditlogs for.
opts = {
  limit: 56, # Integer | Hvor mange logs der skal returneres. Maks. 10000, standard er 1000.
  skip: 56, # Integer | Hvor mange logs der skal springes over, til sideinddeling.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Sorteringsretning på hændelsestidspunktet. Standard er DESC (nyeste først).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Returner kun hændelser udført af dette brugernavn.
  ip: 'ip_example', # String | Returner kun hændelser fra denne IP-adresse.
  crud_type: 'crud_type_example', # String | Returner kun hændelser af denne type: c, r, u, d eller login.
  resource_name: 'resource_name_example', # String | Returner kun hændelser for denne ressource, f.eks. User eller Moderator.
  target_id: 'target_id_example', # String | Returner kun hændelser, hvis berørte objekt har dette id.
  target: 'target_example', # String | Versal-uafhængig substring-match på det berørte objekts label, f.eks. et brugernavn eller en e-mail.
  include_managed_tenants: true # Boolean | Returner også hændelser fra tenants, som denne tenant administrerer.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]