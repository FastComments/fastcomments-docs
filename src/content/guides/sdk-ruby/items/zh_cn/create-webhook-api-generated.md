将一个 URL 订阅到评论事件（REST hook 订阅）。再次将相同的 URL 订阅到相同的事件和域名时，会返回已有的订阅。交付内容使用 HMAC 签名，请参阅 webhooks 指南；旧版 `token` 请求头永远不会发送到 API 订阅。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 响应

返回：[`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/create_webhook_response.rb)

## 示例

[inline-code-attrs-start title = 'create_webhook 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 取消注释以下行以设置 API 密钥的前缀，例如 'Bearer'（默认为 nil）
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