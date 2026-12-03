עבודות האצווה של הטננט (ייבואים, ייצואים, העברות דפים...), מהחדש לישן.

## פרמטרים

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| type | string | query | No | רק עבודות מהסוג הזה, למשל migrate-pages. |
| status | string | query | No | רק עבודות בסטטוס הזה: requested, running, success או failed. |
| skip | integer | query | No | כמה עבודות לדלג עליהן, לצורך עימוד. |

## תשובה

מחזיר: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
  type: 'type_example', # String | רק עבודות מהסוג הזה, למשל migrate-pages.
  status: 'status_example', # String | רק עבודות בסטטוס הזה: requested, running, success או failed.
  skip: 56 # Integer | כמה עבודות לדלג עליהן, לצורך עימוד.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]