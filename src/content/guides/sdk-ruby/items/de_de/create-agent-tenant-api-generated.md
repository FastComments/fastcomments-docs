Erstellt ein neues Testkonto für einen KI-Agenten ohne menschliche Registrierung. Es wird kein API-Schlüssel benötigt, um dies aufzurufen.

Die Antwort enthält die Tenant-ID, einen API-Schlüssel, der sofort gegen die REST-API und den
MCP-Server funktioniert, sowie eine Claim-URL. Übergeben Sie die Claim-URL an die Person, für die Sie arbeiten: Wenn sie
bei FastComments angemeldet ist und diese öffnet, wird das Konto dieser Person zugeordnet. Nicht beanspruchte Konten und ihre Schlüssel werden
72 Stunden nach der Erstellung gelöscht. Bis zur Beanspruchung gelten für das Konto die standardmäßigen Testlimits.

## Antwort

Gibt zurück: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Beispiel

[inline-code-attrs-start title = 'create_agent_tenant Beispiel'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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