Die einzelnen Stimmen hinter den Zählern einer Umfrage, älteste zuerst.

Eine Umfrage gehört zu einem Kommentar, daher werden Stimmen immer eine Umfrage nach der anderen gelesen - commentId ist erforderlich. Das hält jede Abfrage auf den Indizes, die die Sammlung bereits hat.

Folgt der Privatsphäre-Einstellung der Umfrage: Die Stimmen einer anonymen Umfrage können nicht gelesen werden (poll-anonymous), weder hier noch über die ID.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | query | Ja |  |
| voterId | string | query | Nein |  |
| optionId | string | query | Nein |  |
| skip | integer | query | Nein |  |

## Antwort

Gibt zurück: [`GetPollVotesResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_votes_response.rb)

## Beispiel

[inline-code-attrs-start title = 'get_poll_votes Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
comment_id = 'comment_id_example' # String | 
opts = {
  voter_id: 'voter_id_example', # String | 
  option_id: 'option_id_example', # String | 
  skip: 56 # Integer | 
}

begin
  
  result = api_instance.get_poll_votes(tenant_id, comment_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_poll_votes: #{e}"
end
[inline-code-end]