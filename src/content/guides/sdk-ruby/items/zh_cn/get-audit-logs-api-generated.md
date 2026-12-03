## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 | 要读取审计日志的租户。 |
| limit | integer | query | 否 | 返回多少条日志。最大 10000，默认 1000。 |
| skip | integer | query | 否 | 跳过多少条日志，用于分页。 |
| order | string | query | 否 | 事件时间的排序方向。默认为 DESC（最新在前）。 |
| after | integer | query | 否 |  |
| before | integer | query | 否 |  |
| username | string | query | 否 | 仅返回由该用户名执行的事件。 |
| ip | string | query | 否 | 仅返回来自该 IP 地址的事件。 |
| crudType | string | query | 否 | 仅返回该类型的事件：c、r、u、d 或 login。 |
| resourceName | string | query | 否 | 仅返回该资源的事件，例如 User 或 Moderator。 |
| targetId | string | query | 否 | 仅返回受影响对象具有此 id 的事件。 |
| target | string | query | 否 | 对受影响对象的标签（例如用户名或电子邮件）进行不区分大小写的子字符串匹配。 |
| includeManagedTenants | boolean | query | 否 | 同时返回该租户所管理的租户的事件。 |

## 响应

返回：[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## 示例

[inline-code-attrs-start title = 'get_audit_logs 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
tenant_id = 'tenant_id_example' # String | 要读取审计日志的租户。
opts = {
  limit: 56, # Integer | 返回多少条日志。最大 10000，默认 1000。
  skip: 56, # Integer | 跳过多少条日志，用于分页。
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | 事件时间的排序方向。默认为 DESC（最新在前）。
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | 仅返回由该用户名执行的事件。
  ip: 'ip_example', # String | 仅返回来自该 IP 地址的事件。
  crud_type: 'crud_type_example', # String | 仅返回该类型的事件：c、r、u、d 或 login。
  resource_name: 'resource_name_example', # String | 仅返回该资源的事件，例如 User 或 Moderator。
  target_id: 'target_id_example', # String | 仅返回受影响对象具有此 id 的事件。
  target: 'target_example', # String | 对受影响对象的标签（例如用户名或电子邮件）进行不区分大小写的子字符串匹配。
  include_managed_tenants: true # Boolean | 同时返回该租户所管理的租户的事件。
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]