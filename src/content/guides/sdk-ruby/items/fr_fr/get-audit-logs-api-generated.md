## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui | Le tenant pour lequel lire les journaux d'audit. |
| limit | integer | query | Non | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut. |
| skip | integer | query | Non | Nombre de journaux à ignorer, pour la pagination. |
| order | string | query | Non | Sens de tri sur l'heure de l'événement. DESC par défaut (du plus récent au plus ancien). |
| after | integer | query | Non |  |
| before | integer | query | Non |  |
| username | string | query | Non | Renvoyer uniquement les événements effectués par ce nom d'utilisateur. |
| ip | string | query | Non | Renvoyer uniquement les événements provenant de cette adresse IP. |
| crudType | string | query | Non | Renvoyer uniquement les événements de ce type : c, r, u, d ou login. |
| resourceName | string | query | Non | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator. |
| targetId | string | query | Non | Renvoyer uniquement les événements dont l'objet affecté possède cet identifiant. |
| target | string | query | Non | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail. |
| includeManagedTenants | boolean | query | Non | Renvoyer également les événements des tenants gérés par ce tenant. |

## Réponse

Renvoie : [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## Exemple

[inline-code-attrs-start title = 'Exemple get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | Le tenant pour lequel lire les journaux d'audit.
opts = {
  limit: 56, # Integer | Nombre de journaux à renvoyer. Maximum 10000, 1000 par défaut.
  skip: 56, # Integer | Nombre de journaux à ignorer, pour la pagination.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | Sens de tri sur l'heure de l'événement. DESC par défaut (du plus récent au plus ancien).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | Renvoyer uniquement les événements effectués par ce nom d'utilisateur.
  ip: 'ip_example', # String | Renvoyer uniquement les événements provenant de cette adresse IP.
  crud_type: 'crud_type_example', # String | Renvoyer uniquement les événements de ce type : c, r, u, d ou login.
  resource_name: 'resource_name_example', # String | Renvoyer uniquement les événements pour cette ressource, par exemple User ou Moderator.
  target_id: 'target_id_example', # String | Renvoyer uniquement les événements dont l'objet affecté possède cet identifiant.
  target: 'target_example', # String | Correspondance de sous-chaîne insensible à la casse sur le libellé de l'objet affecté, par exemple un nom d'utilisateur ou un e-mail.
  include_managed_tenants: true # Boolean | Renvoyer également les événements des tenants gérés par ce tenant.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]