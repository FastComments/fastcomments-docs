## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要讀取稽核日誌的租戶。 |
| limit | integer | query | 否 | 要返回的日誌數量。最大 10000,預設為 1000。 |
| skip | integer | query | 否 | 要跳過的日誌數量,用於分頁。 |
| order | string | query | 否 | 事件時間的排序方向。預設為 DESC(最新的在前)。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 僅返回由此使用者名稱執行的事件。 |
| ip | string | query | 否 | 僅返回來自此 IP 位址的事件。 |
| crudType | string | query | 否 | 僅返回此類型的事件:c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 僅返回此資源的事件,例如 User 或 Moderator。 |
| targetId | string | query | 否 | 僅返回受影響物件具有此 id 的事件。 |
| target | string | query | 否 | 對受影響物件的標籤進行不區分大小寫的子字串比對,例如使用者名稱或電子郵件。 |
| includeManagedTenants | boolean | query | 否 | 同時返回此租戶所管理的租戶的事件。 |

## 回應

返回:[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## 範例

[inline-code-attrs-start title = 'get_audit_logs 範例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | 要讀取稽核日誌的租戶。
opts = {
  limit: 56, # Integer | 要返回的日誌數量。最大 10000,預設為 1000。
  skip: 56, # Integer | 要跳過的日誌數量,用於分頁。
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | 事件時間的排序方向。預設為 DESC(最新的在前)。
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | 僅返回由此使用者名稱執行的事件。
  ip: 'ip_example', # String | 僅返回來自此 IP 位址的事件。
  crud_type: 'crud_type_example', # String | 僅返回此類型的事件:c、r、u、d 或 login。
  resource_name: 'resource_name_example', # String | 僅返回此資源的事件,例如 User 或 Moderator。
  target_id: 'target_id_example', # String | 僅返回受影響物件具有此 id 的事件。
  target: 'target_example', # String | 對受影響物件的標籤進行不區分大小寫的子字串比對,例如使用者名稱或電子郵件。
  include_managed_tenants: true # Boolean | 同時返回此租戶所管理的租戶的事件。
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]