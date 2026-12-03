Οι μαζικές εργασίες (batch jobs) του tenant (εισαγωγές, εξαγωγές, μετακινήσεις σελίδων...), με τις νεότερες πρώτες.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαραίτητο | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |
| type | string | query | Όχι | Μόνο εργασίες αυτού του τύπου, για παράδειγμα migrate-pages. |
| status | string | query | Όχι | Μόνο εργασίες με αυτή την κατάσταση: requested, running, success ή failed. |
| skip | integer | query | Όχι | Πόσες εργασίες να παραλειφθούν, για σελιδοποίηση. |

## Απάντηση

Επιστρέφει: [`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_batch_jobs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
  type: 'type_example', # String | Μόνο εργασίες αυτού του τύπου, για παράδειγμα migrate-pages.
  status: 'status_example', # String | Μόνο εργασίες με αυτή την κατάσταση: requested, running, success ή failed.
  skip: 56 # Integer | Πόσες εργασίες να παραλειφθούν, για σελιδοποίηση.
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]