Prikaže spletne kljuke (webhooks), konfigurirane za najemnika, vključno z vrsticami, upravljanimi prek nadzorne plošče, in naročninami prek API-ja.

## Parametri

| Ime | Vrsta | Lokacija | Obvezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Da |  |
| event | string | query | Ne |  |
| domain | string | query | Ne |  |
| source | string | query | Ne |  |
| skip | number | query | Ne |  |

## Odgovor

Vrne: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhooks_response.rb)

## Primer

[inline-code-attrs-start title = 'Primer za get_webhooks'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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