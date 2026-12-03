Tworzy nowe konto próbne dla agenta AI bez rejestracji przez człowieka. Wywołanie tego endpointu nie wymaga klucza API.

Odpowiedź zawiera identyfikator tenanta, klucz API działający natychmiast z REST API i serwerem MCP oraz URL do przejęcia konta (claim URL). Przekaż claim URL człowiekowi, dla którego pracujesz: otwarcie go będąc zalogowanym do FastComments przypisze konto do tej osoby. Nieprzejęte konta oraz ich klucze są usuwane 72 godziny po utworzeniu. Do momentu przejęcia konto ma standardowe limity wersji próbnej.

## Odpowiedź

Zwraca: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Przykład

[inline-code-attrs-start title = 'Przykład create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::DefaultApi.new
create_agent_tenant_body = FastCommentsClient::CreateAgentTenantBody.new # CreateAgentTenantBody | 

begin
  
  result = api_instance.create_agent_tenant(create_agent_tenant_body)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_agent_tenant: #{e}"
end
[inline-code-end]