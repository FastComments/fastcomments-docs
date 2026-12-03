Недавни коментари у тачно оном облику који користе webhook доставе, за израду интеграција (на пример sample подаци за Zapier). Сваки догађај доставља исти објекат коментара, тако да `event` само мора бити валидан.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |
| event | string | query | Не |  |
| limit | number | query | Не |  |

## Одговор

Враћа: [`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhook_sample_payloads_response.rb)

## Пример

[inline-code-attrs-start title = 'get_webhook_sample_payloads Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# поставка ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Одкоментариши следећу линију да би поставио префикс за API key, нпр. 'Bearer' (подразумевано nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  limit: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhook_sample_payloads(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhook_sample_payloads: #{e}"
end
[inline-code-end]