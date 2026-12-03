租户的批量任务（导入、导出、页面迁移等），按最新优先排序。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| type | string | query | 否 | 仅返回该类型的任务，例如 migrate-pages。 |
| status | string | query | 否 | 仅返回处于该状态的任务：requested、running、success 或 failed。 |
| skip | integer | query | 否 | 要跳过的任务数量，用于分页。 |

## 响应

返回：[`GetBatchJobsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_batch_jobs_api_response.rb)

## 示例

[inline-code-attrs-start title = 'get_batch_jobs 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 如需为 API 密钥设置前缀（例如 'Bearer'），请取消下面一行的注释（默认为 nil）
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
opts = {
  type: 'type_example', # String | 仅返回该类型的任务，例如 migrate-pages。
  status: 'status_example', # String | 仅返回处于该状态的任务：requested、running、success 或 failed。
  skip: 56 # Integer | 要跳过的任务数量，用于分页。
}

begin
  
  result = api_instance.get_batch_jobs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_batch_jobs: #{e}"
end
[inline-code-end]