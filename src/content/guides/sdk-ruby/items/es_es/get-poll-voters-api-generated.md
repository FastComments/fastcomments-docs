Quién votó por qué opción. Las encuestas anónimas nunca responden, las encuestas solo para administradores responden únicamente para un administrador o moderador.

## Parámetros

| Nombre | Tipo | Ubicación | Requerido | Descripción |
|------|------|----------|----------|-------------|
| tenantId | string | path | Sí |  |
| commentId | string | path | Sí |  |
| urlId | string | query | No |  |
| page | integer | query | No |  |
| search | string | query | No |  |
| sso | string | query | No |  |

## Respuesta

Devuelve: [`GetPollVoterNamesSuccessResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_poll_voter_names_success_response.rb)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de get_poll_voters'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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