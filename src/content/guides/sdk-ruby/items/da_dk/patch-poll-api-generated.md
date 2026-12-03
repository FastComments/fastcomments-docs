Rediger en afstemning på stedet, og bevar dens stemmetal: ændr spørgsmålet, giv en mulighed nyt navn, luk eller genåbn den,
eller ændr, hvem der kan se vælgerne. Muligheder adresseres via id - for at tilføje, fjerne eller omstokke dem, skal du PUT'e hele listen.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Svar

Returnerer: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Eksempel

[inline-code-attrs-start title = 'patch_poll Eksempel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
comment_poll_patch = FastCommentsClient::CommentPollPatch.new # CommentPollPatch | 

begin
  
  result = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->patch_poll: #{e}"
end
[inline-code-end]