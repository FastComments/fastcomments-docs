## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sim | O tenant para o qual ler os logs de auditoria. |
| limit | integer | query | Não | Quantos logs retornar. Máximo de 10000, padrão 1000. |
| skip | integer | query | Não | Quantos logs pular, para paginação. |
| order | string | query | Não | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro). |
| after | integer | query | Não |  |
| before | integer | query | Não |  |
| username | string | query | Não | Retornar apenas eventos realizados por este nome de usuário. |
| ip | string | query | Não | Retornar apenas eventos deste endereço IP. |
| crudType | string | query | Não | Retornar apenas eventos deste tipo: c, r, u, d ou login. |
| resourceName | string | query | Não | Retornar apenas eventos para este recurso, ex.: User ou Moderator. |
| targetId | string | query | Não | Retornar apenas eventos cujo objeto afetado tenha este id. |
| target | string | query | Não | Correspondência de substring sem diferenciar maiúsculas e minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou email. |
| includeManagedTenants | boolean | query | Não | Também retornar eventos de tenants gerenciados por este tenant. |

## Resposta

Retorna: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | O tenant para o qual ler os logs de auditoria.
opts = {
  limit: 56, # Integer | Quantos logs retornar. Máximo de 10000, padrão 1000.
  skip: 56, # Integer | Quantos logs pular, para paginação.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Direção de ordenação pelo horário do evento. Padrão DESC (mais recentes primeiro).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Retornar apenas eventos realizados por este nome de usuário.
  ip: 'ip_example', # String | Retornar apenas eventos deste endereço IP.
  crud_type: 'crud_type_example', # String | Retornar apenas eventos deste tipo: c, r, u, d ou login.
  resource_name: 'resource_name_example', # String | Retornar apenas eventos para este recurso, ex.: User ou Moderator.
  target_id: 'target_id_example', # String | Retornar apenas eventos cujo objeto afetado tenha este id.
  target: 'target_example', # String | Correspondência de substring sem diferenciar maiúsculas e minúsculas no rótulo do objeto afetado, ex.: um nome de usuário ou email.
  include_managed_tenants: true # Boolean | Também retornar eventos de tenants gerenciados por este tenant.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]