就地编辑投票并保留其计票数据：更改问题、重新标注选项、关闭或重新打开投票，或更改谁可以查看投票者。选项通过 id 定位——如需添加、删除或重新排序选项，请 PUT 完整列表。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |

## 响应

返回：[`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## 示例

[inline-code-attrs-start title = 'patch_poll 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 如需为 API 密钥设置前缀（例如 'Bearer'，默认为 nil），请取消注释以下行
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
comment_poll_patch = FastCommentsClient::CommentPollPatch.new # CommentPollPatch | 

begin
  
  result = api_instance.patch_poll(tenant_id, comment_id, comment_poll_patch)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->patch_poll: #{e}"
end
[inline-code-end]