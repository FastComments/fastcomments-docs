## Parâmetros

| Nome | Tipo | Local | Obrigatório | Descrição |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sim |  |
| urlId | string | query | Sim |  |
| sso | string | query | Não |  |
| includeUserInfo | string | query | Não | Quando definido, retorna os usuários para cada id de reação (avatars e usernames). Apenas "public" é aceito, o que omite perfis privados. |

## Resposta

Retorna: [`GetV2PageReacts`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v2_page_reacts.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de get_v2_page_reacts'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | Quando definido, retorna os usuários para cada id de reação (avatars e usernames). Apenas \"public\" é aceito, o que omite perfis privados.
}

begin
  
  result = api_instance.get_v2_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v2_page_reacts: #{e}"
end
[inline-code-end]