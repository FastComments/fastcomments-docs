Die Batch-Jobs des Tenants (Importe, Exporte, Seitenmigrationen...), neueste zuerst.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nein | Nur Jobs dieses Typs, zum Beispiel migrate-pages. |
| status | string | query | Nein | Nur Jobs mit diesem Status: requested, running, success oder failed. |
| skip | integer | query | Nein | Wie viele Jobs übersprungen werden sollen, für die Paginierung. |

## Antwort

Gibt zurück: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Beispiel

[inline-code-attrs-start title = 'get_batch_jobs Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
  type: 'type_example', # String | Nur Jobs dieses Typs, zum Beispiel migrate-pages.
  status: 'status_example', # String | Nur Jobs mit diesem Status: requested, running, success oder failed.
  skip: 56 # Integer | Wie viele Jobs übersprungen werden sollen, für die Paginierung.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]