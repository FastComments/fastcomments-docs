Ποιος ψήφισε για ποια επιλογή. Οι ανώνυμες ψηφοφορίες δεν απαντούν ποτέ, οι ψηφοφορίες μόνο για διαχειριστές απαντούν μόνο για διαχειριστή ή συντονιστή.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαιτείται | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ναι |  |
| commentId | string | path | Ναι |  |
| urlId | string | query | Όχι |  |
| page | integer | query | Όχι |  |
| search | string | query | Όχι |  |
| sso | string | query | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_voter_names_success_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα get_poll_voters'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
opts = {
  url_id: 'url_id_example', # String | 
  page: 56, # Integer | 
  search: 'search_example', # String | 
  sso: 'sso_example' # String | 
}

begin
  
  result = api_instance.get_poll_voters(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_poll_voters: #{e}"
end
[inline-code-end]