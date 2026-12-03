Priložite anketu komentaru ili postavite kompletno stanje ankete koju već ima.

Opcije se uparuju po id: opcija poslata sa id-jem postojeće opcije zadržava svoje glasove (i preuzima novi label i poziciju), opcija poslata bez id-ja se dodaje, a postojeće opcije koje izostavite sa liste se uklanjaju zajedno sa glasovima datim na njima.

Ako ne zadržite nijedan postojeći id opcije na anketi koja ima glasove, svi glasovi se brišu, pa u tom slučaju treba replaceVotes=true.

## Parametri

| Name | Type | Location | Required | Description |
|------|------|----------|----------|-------------|
| tenantId | string | query | Yes |  |
| commentId | string | path | Yes |  |
| replaceVotes | boolean | query | No |  |

## Odgovor

Vraća: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Primer

[inline-code-attrs-start title = 'put_poll Primer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
comment_poll_put_input = FastCommentsClient::CommentPollPutInput.new({question: 'question_example', options: [FastCommentsClient::CommentPollOptionInput.new({label: 'label_example'})]}) # CommentPollPutInput | 
opts = {
  replace_votes: true # Boolean | 
}

begin
  
  result = api_instance.put_poll(tenant_id, comment_id, comment_poll_put_input, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->put_poll: #{e}"
end
[inline-code-end]