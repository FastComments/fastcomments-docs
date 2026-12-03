## Parametri

| Nome | Tipo | Posizione | Obbligatorio | Descrizione |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sì |  |
| urlId | string | query | Sì |  |
| sso | string | query | No |  |
| includeUserInfo | string | query | No | Se impostato, restituisce gli utenti che hanno messo "mi piace" alla pagina (avatar e nomi utente). Viene accettato solo "public", che omette i profili privati. |

## Risposta

Restituisce: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v1_page_likes.rb)

## Esempio

[inline-code-attrs-start title = 'Esempio di get_v1_page_likes'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | Se impostato, restituisce gli utenti che hanno messo "mi piace" alla pagina (avatar e nomi utente). Viene accettato solo \"public\", che omette i profili privati.
}

begin
  
  result = api_instance.get_v1_page_likes(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v1_page_likes: #{e}"
end
[inline-code-end]