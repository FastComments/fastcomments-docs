Wer für welche Option abgestimmt hat. Anonyme Umfragen antworten nie, Admin-only-Umfragen antworten nur für einen Admin oder Moderator.

## Parameter

| Name | Typ | Ort | Erforderlich | Beschreibung |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| commentId | string | path | Ja |  |
| urlId | string | query | Nein |  |
| page | integer | query | Nein |  |
| search | string | query | Nein |  |
| sso | string | query | Nein |  |

## Antwort

Gibt zurück: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_voter_names_success_response.rb)

## Beispiel

[inline-code-attrs-start title = 'get_poll_voters Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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