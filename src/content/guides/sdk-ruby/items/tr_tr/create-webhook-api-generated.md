Bir URL'yi bir yorum olayına abone eder (REST hook subscribe). Aynı URL'yi aynı olay ve alan adına tekrar abone etmek, mevcut aboneliği döndürür. Teslimatlar HMAC ile imzalanır, bkz. webhooks rehberi; eski `token` başlığı API aboneliklerine asla gönderilmez.

## Parametreler

| Ad | Tür | Konum | Zorunlu | Açıklama |
|------|------|----------|----------|-------------|
| tenantId | string | query | Evet |  |

## Yanıt

Döndürür: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_webhook_response.rb)

## Örnek

[inline-code-attrs-start title = 'create_webhook Örneği'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# yetkilendirme kurulumu
FastCommentsClient.configure do |config|
  # API key yetkilendirmesini yapılandır: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # API anahtarı için bir önek ayarlamak üzere aşağıdaki satırın yorumunu kaldırın, örn. 'Bearer' (varsayılan nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
create_webhook_params = FastCommentsClient::CreateWebhookParams.new({url: 'url_example', event: FastCommentsClient::WebhookEventName::COMMENT_CREATED}) # CreateWebhookParams | 

begin
  
  result = api_instance.create_webhook(tenant_id, create_webhook_params)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->create_webhook: #{e}"
end
[inline-code-end]