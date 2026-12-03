列出为租户配置的 webhooks，包括仪表板管理的条目和 API 订阅。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| event | string | query | 否 |  |
| domain | string | query | 否 |  |
| source | string | query | 否 |  |
| skip | number | query | 否 |  |

## 响应

返回：[`GetWebhooksResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhooks_response.rb)

## 示例

[inline-code-attrs-start title = 'get_webhooks 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 如需为 API 密钥设置前缀（例如 'Bearer'），请取消注释以下行（默认为 nil）
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  event: FastCommentsClient::WebhookEventName::COMMENT_CREATED, # WebhookEventName | 
  domain: 'domain_example', # String | 
  source: FastCommentsClient::WebhookSource::DASHBOARD, # WebhookSource | 
  skip: 1.2 # Float | 
}

begin
  
  result = api_instance.get_webhooks(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_webhooks: #{e}"
end
[inline-code-end]