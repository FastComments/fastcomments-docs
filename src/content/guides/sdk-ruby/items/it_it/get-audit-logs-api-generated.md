## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì | Il tenant per cui leggere i log di audit. |
| limit | integer | query | No | Quanti log restituire. Massimo 10000, predefinito 1000. |
| skip | integer | query | No | Quanti log saltare, per la paginazione. |
| order | string | query | No | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente). |
| after | integer | query | No |  |
| before | integer | query | No |  |
| username | string | query | No | Restituisce solo gli eventi eseguiti da questo nome utente. |
| ip | string | query | No | Restituisce solo gli eventi provenienti da questo indirizzo IP. |
| crudType | string | query | No | Restituisce solo gli eventi di questo tipo: c, r, u, d o login. |
| resourceName | string | query | No | Restituisce solo gli eventi per questa risorsa, ad es. User o Moderator. |
| targetId | string | query | No | Restituisce solo gli eventi il cui oggetto interessato ha questo id. |
| target | string | query | No | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email. |
| includeManagedTenants | boolean | query | No | Restituisce anche gli eventi dei tenant gestiti da questo tenant. |

## Risposta

Restituisce: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | Il tenant per cui leggere i log di audit.
opts = {
  limit: 56, # Integer | Quanti log restituire. Massimo 10000, predefinito 1000.
  skip: 56, # Integer | Quanti log saltare, per la paginazione.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Direzione di ordinamento sull'ora dell'evento. Predefinito DESC (dal più recente).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Restituisce solo gli eventi eseguiti da questo nome utente.
  ip: 'ip_example', # String | Restituisce solo gli eventi provenienti da questo indirizzo IP.
  crud_type: 'crud_type_example', # String | Restituisce solo gli eventi di questo tipo: c, r, u, d o login.
  resource_name: 'resource_name_example', # String | Restituisce solo gli eventi per questa risorsa, ad es. User o Moderator.
  target_id: 'target_id_example', # String | Restituisce solo gli eventi il cui oggetto interessato ha questo id.
  target: 'target_example', # String | Corrispondenza di sottostringa senza distinzione tra maiuscole e minuscole sull'etichetta dell'oggetto interessato, ad es. un nome utente o un'email.
  include_managed_tenants: true # Boolean | Restituisce anche gli eventi dei tenant gestiti da questo tenant.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]