为评论附加投票，或设置其已有投票的完整状态。

选项通过 id 匹配：发送带有现有选项 id 的选项会保留其投票（并采用新的标签和位置），发送不带 id 的选项会被添加，而列表中未包含的现有选项将连同其投票一起被删除。

如果在一个已有投票的投票项上不保留任何现有选项 id，则会删除所有投票，因此需要设置 replaceVotes=true。

## 参数

| 名称 | 类型 | 位置 | 必填 | 描述 |
|------|------|----------|----------|-------------|
| tenantId | string | query | 是 |  |
| commentId | string | path | 是 |  |
| replaceVotes | boolean | query | 否 |  |

## 响应

返回：[`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## 示例

[inline-code-attrs-start title = 'put_poll 示例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 设置授权
FastCommentsClient.configure do |config|
  # 配置 API 密钥授权：api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # 取消注释以下一行以设置 API 密钥的前缀，例如 'Bearer'（默认为 nil）
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 
comment_poll_put_input = FastCommentsClient::CommentPollPutInput.new({question: 'question_example', options: [FastCommentsClient::CommentPollOptionInput.new({label: 'label_example'})]}) # CommentPollPutInput | 
opts = {
  replace_votes: true # Boolean | 
}

begin
  
  result = api_instance.put_poll(tenant_id, comment_id, comment_poll_put_input, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->put_poll: #{e}"
end
[inline-code-end]