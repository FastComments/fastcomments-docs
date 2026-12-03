Εμφανίζει τα webhooks που έχουν ρυθμιστεί για τον tenant, τόσο τις γραμμές που διαχειρίζεται το dashboard όσο και τις συνδρομές μέσω API.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| event | string | query | Όχι |  |
| domain | string | query | Όχι |  |
| source | string | query | Όχι |  |
| skip | number | query | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhooks_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_webhooks'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# ρύθμιση εξουσιοδότησης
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