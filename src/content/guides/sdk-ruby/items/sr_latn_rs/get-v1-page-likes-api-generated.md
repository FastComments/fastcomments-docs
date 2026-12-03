## Parametri

| Naziv | Tip | Lokacija | Obavezno | Opis |
|------|------|----------|----------|-------------|
| tenantId | string | path | Da |  |
| urlId | string | query | Da |  |
| sso | string | query | Ne |  |
| includeUserInfo | string | query | Ne | Kada je postavljeno, vraća korisnike kojima se svidela stranica (avatari i korisnička imena). Prihvaćena je samo vrednost "public", koja izostavlja privatne profile. |

## Odgovor

Vraća: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v1_page_likes.rb)

## Primer

[inline-code-attrs-start title = 'get_v1_page_likes Primer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | Kada je postavljeno, vraća korisnike kojima se svidela stranica (avatari i korisnička imena). Prihvaćena je samo vrednost \"public\", koja izostavlja privatne profile.
}

begin
  
  result = api_instance.get_v1_page_likes(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v1_page_likes: #{e}"
end
[inline-code-end]