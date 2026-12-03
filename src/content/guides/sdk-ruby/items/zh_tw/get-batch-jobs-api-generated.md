租戶的批次工作(匯入、匯出、頁面遷移等),按最新優先排序。

## 參數

| 名稱 | 類型 | 位置 | 必填 | 說明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 僅限此類型的工作,例如 migrate-pages。 |
| status | string | query | 否 | 僅限處於此狀態的工作:requested、running、success 或 failed。 |
| skip | integer | query | 否 | 要跳過的工作數量,用於分頁。 |

## 回應

回傳:[`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## 範例

[inline-code-attrs-start title = 'get_batch_jobs 範例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
opts = {
  type: 'type_example', # String | 僅限此類型的工作,例如 migrate-pages。
  status: 'status_example', # String | 僅限處於此狀態的工作:requested、running、success 或 failed。
  skip: 56 # Integer | 要跳過的工作數量,用於分頁。
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]