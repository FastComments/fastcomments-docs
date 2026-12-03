Crea un nuovo account di prova per un agente AI senza una registrazione umana. Non è necessaria alcuna API key per chiamare questo endpoint.

La risposta contiene il tenant id, una API key che funziona immediatamente con la REST API e il server MCP, e un claim URL. Fornisci il claim URL alla persona per cui stai lavorando: aprendolo mentre si è connessi a FastComments, l'account viene associato a lei. Gli account non rivendicati, e le loro chiavi, vengono eliminati 72 ore dopo la creazione. Fino alla rivendicazione, l'account ha i limiti standard della prova.

## Response

Returns: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Example

[inline-code-attrs-start title = 'Esempio di create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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