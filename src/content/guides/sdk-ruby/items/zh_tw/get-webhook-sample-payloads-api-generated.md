完全符合 webhook 傳遞格式的最新留言，適合用於建立整合(例如 Zapier 的範例資料)。每個事件都傳遞相同的留言物件,因此 `event` 只需為有效值即可。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| event | string | query | 否 |  |
| limit | number | query | 否 |  |

## 回應

回傳:[`GetWebhookSamplePayloadsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_webhook_sample_payloads_response.rb)

## 範例

[inline-code-attrs-start title = 'get_webhook_sample_payloads 範例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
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