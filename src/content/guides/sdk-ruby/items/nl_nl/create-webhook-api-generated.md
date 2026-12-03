Abonneert een URL op een comment-gebeurtenis (REST hook subscribe). Als dezelfde URL opnieuw wordt geabonneerd op dezelfde gebeurtenis en hetzelfde domein, wordt de bestaande abonnement geretourneerd. Leveringen zijn ondertekend met HMAC, zie de webhooks-gids; de verouderde `token`-header wordt nooit verzonden naar API-abonnementen.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |

## Response

Retourneert: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_webhook_response.rb)

## Voorbeeld

[inline-code-attrs-start title = 'create_webhook Voorbeeld'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# autorisatie instellen
FastCommentsClient.configure do |config|
  # Configureer API key autorisatie: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Haal de volgende regel uit commentaar om een prefix voor de API key in te stellen, bijv. 'Bearer' (standaard nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
create_webhook_params = FastCommentsClient::CreateWebhookParams.new({url: 'url_example', event: FastCommentsClient::WebhookEventName::COMMENT_CREATED}) # CreateWebhookParams | 

begin
  
  result = api_instance.create_webhook(tenant_id, create_webhook_params)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_webhook: #{e}"
end
[inline-code-end]