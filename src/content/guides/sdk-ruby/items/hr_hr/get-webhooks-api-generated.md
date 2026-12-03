Navodi webhooks konfigurirane za tenant, uključujući retke upravljane putem dashboarda i API pretplate.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| domain | string | query | Ne |  |
| source | string | query | Ne |  |
| skip | number | query | Ne |  |

## Odgovor

Vraća: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhooks_response.rb)

## Primjer

[inline-code-attrs-start title = 'get_webhooks primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# postavljanje autorizacije
FastCommentsClient.configure do |config|
  # Konfiguriraj API ključ autorizaciju: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Otkomentiraj sljedeći redak za postavljanje prefiksa API ključa, npr. 'Bearer' (zadano je nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  domain: 'domain_example', # String | 
  source: FastCommentsClient::WebhookSource::DASHBOARD, # WebhookSource | 
  skip: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhooks(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhooks: #{e}"
end
[inline-code-end]