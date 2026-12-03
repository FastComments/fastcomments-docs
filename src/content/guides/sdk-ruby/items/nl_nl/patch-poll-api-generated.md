Bewerk een poll ter plekke, waarbij de tellingen behouden blijven: wijzig de vraag, hernoem een optie, sluit de poll of heropen deze,
of wijzig wie de stemmers mag zien. Opties worden aangeduid met id - om ze toe te voegen, te verwijderen of te herordenen, stuur je de volledige lijst via PUT.

## Parameters

| Naam | Type | Locatie | Verplicht | Beschrijving |
|------|------|----------|----------|-------------|
| tenantId | string | query | Ja |  |
| commentId | string | path | Ja |  |

## Response

Geeft terug: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## Voorbeeld

[inline-code-attrs-start title = 'patch_poll Voorbeeld'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# autorisatie instellen
FastCommentsClient.configure do |config|
  # Configureer API-sleutelautorisatie: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Haal de volgende regel uit commentaar om een prefix voor de API-sleutel in te stellen, bijv. 'Bearer' (standaard nil)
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