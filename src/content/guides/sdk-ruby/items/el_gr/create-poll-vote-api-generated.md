Καταγραφή ψήφου σε δημοσκόπηση ή μετακίνηση υπάρχουσας ψήφου σε άλλη επιλογή. Κάθε ψηφοφόρος έχει το πολύ μία ψήφο ανά δημοσκόπηση, οπότε η επίκληση αυτής της μεθόδου ξανά για τον ίδιο ψηφοφόρο μετακινεί την ψήφο του αντί να προσθέσει νέα.

Αυτό τηρεί τις ρυθμίσεις δημοσκοπήσεων του ιστότοπου: αν η ψηφοφορία έχει οριστεί μόνο για συνδεδεμένους χρήστες, μια ψήφος μόνο με anonUserId απορρίπτεται, και οι ανώνυμες ψήφοι υπόκεινται σε rate limit ανά IP ανά δημοσκόπηση.

## Παράμετροι

| Όνομα | Τύπος | Τοποθεσία | Απαραίτητο | Περιγραφή |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ναι |  |

## Απάντηση

Επιστρέφει: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_poll_vote_response.rb)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα create_poll_vote'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
create_poll_vote_body = FastCommentsClient::CreatePollVoteBody.new({comment_id: 'comment_id_example', option_id: 'option_id_example'}) # CreatePollVoteBody | 

begin
  
  result = api_instance.create_poll_vote(tenant_id, create_poll_vote_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_poll_vote: #{e}"
end
[inline-code-end]