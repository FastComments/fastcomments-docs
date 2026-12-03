Oversætter de givne kommentarer til widget-lokalet. Kun tilgængelig når den matchende widget-tilpasningsregel har Comment Translation sat til Automatic eller Manual.

## Parametre

| Navn | Type | Placering | Påkrævet | Beskrivelse |
|------|------|----------|----------|-------------|
| tenantId | string | path | Ja |  |
| urlId | string | query | Ja |  |
| sso | string | query | Nej |  |
| locale | string | query | Nej |  |

## Svar

Returnerer: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/comment_translations_response.rb)

## Eksempel

[inline-code-attrs-start title = 'translate_comments Eksempel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
comment_translations_request = FastCommentsClient::CommentTranslationsRequest.new({comment_ids: ['comment_ids_example']}) # CommentTranslationsRequest | 
opts = {
  sso: 'sso_example', # String | 
  locale: 'locale_example' # String | 
}

begin
  
  result = api_instance.translate_comments(tenant_id, url_id, comment_translations_request, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->translate_comments: #{e}"
end
[inline-code-end]