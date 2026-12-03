識別目前使用的憑證：其所屬的租戶，以及(對於 OAuth 權杖)授權該權杖的使用者。
整合功能會使用此端點來測試連線並為其加上標籤。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |

## 回應

回傳:[`GetMeResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_me_response.rb)

## 範例

[inline-code-attrs-start title = 'get_me 範例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 設定授權
FastCommentsClient.configure do |config|
  # 設定 API 金鑰授權:api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 取消以下行的註解以設定 API 金鑰的前綴,例如 'Bearer'(預設為 nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 

begin
  
  result = api_instance.get_me(tenant_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_me: #{e}"
end
[inline-code-end]