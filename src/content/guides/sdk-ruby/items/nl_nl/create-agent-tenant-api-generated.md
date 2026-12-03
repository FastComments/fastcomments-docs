Maakt een nieuw proefaccount aan voor een AI-agent zonder menselijke registratie. Er is geen API-sleutel nodig om dit aan te roepen.

Het antwoord bevat de tenant-id, een API-sleutel die direct werkt tegen de REST API en de MCP-server, en een claim-URL. Geef de claim-URL aan de mens voor wie je werkt: door deze te openen terwijl je bent ingelogd bij FastComments wordt het account aan die persoon gekoppeld. Niet-geclaimde accounts, en hun sleutels, worden 72 uur na aanmaak verwijderd. Tot het geclaimd is, gelden voor het account de standaard proefbeperkingen.

## Response

Retourneert: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Voorbeeld

[inline-code-attrs-start title = 'create_agent_tenant Voorbeeld'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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