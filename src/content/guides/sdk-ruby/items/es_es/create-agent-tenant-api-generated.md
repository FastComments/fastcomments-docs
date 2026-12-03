Crea una nueva cuenta de prueba para un agente de IA sin un registro humano. No se necesita ninguna clave de API para llamar a esto.

La respuesta contiene el id del tenant, una clave de API que funciona inmediatamente contra la API REST y el servidor MCP, y una URL de reclamación. Entrega la URL de reclamación a la persona para la que trabajas: al abrirla estando conectado a FastComments, la cuenta queda vinculada a esa persona. Las cuentas no reclamadas, junto con sus claves, se eliminan 72 horas después de su creación. Hasta que se reclame, la cuenta tiene los límites estándar de la prueba.

## Respuesta

Devuelve: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de create_agent_tenant'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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