Ustvari nov poskusni račun za AI agenta brez človeške prijave. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in
MCP strežniku, ter URL za prevzem (claim URL). URL za prevzem posredujte človeku, za katerega delate: če ga odprete,
medtem ko ste prijavljeni v FastComments, se račun poveže z njim. Neprevzeti računi in njihovi ključi
se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve poskusnega obdobja.

## Odgovor

Vrne: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Primer

[inline-code-attrs-start title = 'Primer za create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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