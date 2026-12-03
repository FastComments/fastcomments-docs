Претплаћује URL на догађај коментара (REST hook претплата). Поновна претплата истог URL-а на исти
догађај и домен враћа постојећу претплату. Испоруке су потписане HMAC-ом, погледајте водич за
webhooks; застарели `token` header се никада не шаље API претплатама.

## Параметри

| Назив | Тип | Локација | Обавезно | Опис |
|------|------|----------|----------|-------------|
| tenantId | string | query | Да |  |

## Одговор

Враћа: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_webhook_response.rb)

## Пример

[inline-code-attrs-start title = 'create_webhook Пример'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# поставка ауторизације
FastCommentsClient.configure do |config|
  # Конфигуриши API key ауторизацију: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Откоментариши следећу линију да поставиш префикс за API key, нпр. 'Bearer' (подразумевано nil)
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