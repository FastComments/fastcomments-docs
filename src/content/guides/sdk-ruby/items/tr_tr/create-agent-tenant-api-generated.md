İnsan kaydı olmadan bir AI ajanı için yeni bir deneme hesabı oluşturur. Bu çağrı için API anahtarı gerekmez.

Yanıt; tenant id, REST API ve MCP sunucusuna karşı hemen çalışabilen bir API anahtarı ve bir claim URL içerir. Claim URL'yi çalıştığınız kişiye verin: FastComments'e giriş yapmışken açıldığında hesabı ona bağlar. Talep edilmemiş (unclaimed) hesaplar ve anahtarları, oluşturulduktan 72 saat sonra silinir. Talep edilene kadar hesap standart deneme limitlerine sahiptir.

## Yanıt

Döndürür: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_agent_tenant_response.rb)

## Örnek

[inline-code-attrs-start title = 'create_agent_tenant Örneği'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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