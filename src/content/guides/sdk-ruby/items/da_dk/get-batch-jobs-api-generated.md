Lejens batchjobs (imports, eksporter, sidemigreringer...), nyeste først.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| type | string | query | Nej | Kun jobs af denne type, f.eks. migrate-pages. |
| status | string | query | Nej | Kun jobs med denne status: requested, running, success eller failed. |
| skip | integer | query | Nej | Hvor mange jobs der skal springes over, til sideinddeling. |

## Svar

Returnerer: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Eksempel

[inline-code-attrs-start title = 'get_batch_jobs Eksempel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
  type: 'type_example', # String | Kun jobs af denne type, f.eks. migrate-pages.
  status: 'status_example', # String | Kun jobs med denne status: requested, running, success eller failed.
  skip: 56 # Integer | Hvor mange jobs der skal springes over, til sideinddeling.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]