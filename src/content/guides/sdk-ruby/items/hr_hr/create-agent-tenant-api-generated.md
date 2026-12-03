Stvara novi probni račun za AI agenta bez ljudske registracije. Za pozivanje ovoga nije potreban API ključ.

Odgovor sadrži ID tenanta, API ključ koji odmah radi s REST API-jem i MCP serverom, te URL za preuzimanje računa. Dajte URL za preuzimanje osobi za koju radite: otvaranjem dok ste prijavljeni u FastComments račun se povezuje s njom. Nepreuzeti računi i njihovi ključevi brišu se 72 sata nakon stvaranja. Do preuzimanja račun ima standardna ograničenja probnog razdoblja.

## Odgovor

Vraća: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Primjer

[inline-code-attrs-start title = 'create_agent_tenant Primjer'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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