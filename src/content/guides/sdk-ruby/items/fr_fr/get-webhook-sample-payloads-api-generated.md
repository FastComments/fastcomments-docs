Commentaires récents exactement au format utilisé par les livraisons de webhooks, pour la création d'intégrations (par exemple les données d'exemple Zapier). Chaque événement livre le même objet commentaire, donc seul `event` doit être valide.

## Paramètres

| Nom | Type | Emplacement | Requis | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Oui |  |
| event | string | query | Non |  |
| limit | number | query | Non |  |

## Réponse

Retourne : [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhook_sample_payloads_response.rb)

## Exemple

[inline-code-attrs-start title = 'Exemple de get_webhook_sample_payloads'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# configuration de l'autorisation
FastCommentsClient.configure do |config|
  # Configurer l'autorisation par clé API : api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Décommentez la ligne suivante pour définir un préfixe pour la clé API, par exemple 'Bearer' (par défaut nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  limit: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhook_sample_payloads(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhook_sample_payloads: #{e}"
end
[inline-code-end]