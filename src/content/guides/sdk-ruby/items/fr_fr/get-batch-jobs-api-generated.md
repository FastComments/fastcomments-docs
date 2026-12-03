Les tâches par lots du tenant (imports, exports, migrations de pages...), les plus récentes d'abord.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |
| type | string | query | Non | Uniquement les tâches de ce type, par exemple migrate-pages. |
| status | string | query | Non | Uniquement les tâches ayant ce statut : requested, running, success ou failed. |
| skip | integer | query | Non | Nombre de tâches à ignorer, pour la pagination. |

## Réponse

Retourne : [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Exemple

[inline-code-attrs-start title = 'Exemple get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configuration de l'autorisation
FastCommentsClient.configure do |config|
  # Configurer l'autorisation par clé API : api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Décommentez la ligne suivante pour définir un préfixe pour la clé API, par ex. 'Bearer' (par défaut nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | Uniquement les tâches de ce type, par exemple migrate-pages.
  status: 'status_example', # String | Uniquement les tâches ayant ce statut : requested, running, success ou failed.
  skip: 56 # Integer | Nombre de tâches à ignorer, pour la pagination.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]