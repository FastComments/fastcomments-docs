Commenti recenti esattamente nel formato utilizzato dalle consegne webhook, per creare integrazioni (ad esempio dati di esempio per
Zapier). Ogni evento consegna lo stesso oggetto commento, quindi `event` deve solo essere valido.

## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | query | Sì |  |
| event | string | query | No |  |
| limit | number | query | No |  |

## Risposta

Restituisce: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhook_sample_payloads_response.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_webhook_sample_payloads'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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