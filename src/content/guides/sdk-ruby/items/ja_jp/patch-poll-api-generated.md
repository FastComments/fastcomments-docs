集計を保持したまま投票をその場で編集します: 質問の変更、選択肢のラベル変更、投票の締め切り・再開、投票者の閲覧権限の変更などが可能です。選択肢は id で指定されます。選択肢の追加、削除、並べ替えを行うには、リスト全体を PUT してください。

## パラメーター

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| commentId | string | path | はい |  |

## レスポンス

戻り値: [`SavePollResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/save_poll_response.rb)

## 例

[inline-code-attrs-start title = 'patch_poll の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# 認証のセットアップ
FastCommentsClient.configure do |config|
  # APIキー認証を設定: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # APIキーにプレフィックスを設定する場合は以下の行のコメントを解除してください。例: 'Bearer' (デフォルトは nil)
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