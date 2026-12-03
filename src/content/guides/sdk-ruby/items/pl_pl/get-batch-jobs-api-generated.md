Zadania wsadowe dzierżawy (importy, eksporty, migracje stron...), od najnowszych.

## Parametry

| Nazwa | Typ | Lokalizacja | Wymagany | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | query | Tak |  |
| type | string | query | Nie | Tylko zadania tego typu, na przykład migrate-pages. |
| status | string | query | Nie | Tylko zadania o tym statusie: requested, running, success lub failed. |
| skip | integer | query | Nie | Ile zadań pominąć, dla stronicowania. |

## Odpowiedź

Zwraca: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Przykład

[inline-code-attrs-start title = 'Przykład get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
  type: 'type_example', # String | Tylko zadania tego typu, na przykład migrate-pages.
  status: 'status_example', # String | Tylko zadania o tym statusie: requested, running, success lub failed.
  skip: 56 # Integer | Ile zadań pominąć, dla stronicowania.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]