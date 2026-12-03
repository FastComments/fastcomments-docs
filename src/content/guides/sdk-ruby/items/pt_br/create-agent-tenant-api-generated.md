Cria uma nova conta de teste para um agente de IA sem cadastro humano. Nenhuma chave de API é necessária para chamar este endpoint.

A resposta contém o id do tenant, uma chave de API que funciona imediatamente contra a REST API e o
servidor MCP, e uma URL de reivindicação (claim URL). Forneça a claim URL à pessoa para quem você está trabalhando: ao abri-la
enquanto logado no FastComments, a conta é vinculada a ela. Contas não reivindicadas, e suas chaves, são
excluídas 72 horas após a criação. Até serem reivindicadas, as contas possuem os limites padrão de teste.

## Resposta

Retorna: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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