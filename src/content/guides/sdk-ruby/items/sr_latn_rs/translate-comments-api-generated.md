Prevodi date komentare na jezik vidžeta. Dostupno samo kada odgovarajuće pravilo prilagođavanja vidžeta ima Comment Translation postavljeno na Automatic ili Manual.

## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| locale | string | query | Ne |  |

## Odgovor

Vraća: [`CommentTranslationsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/comment_translations_response.rb)

## Primer

[inline-code-attrs-start title = 'translate_comments Primer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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