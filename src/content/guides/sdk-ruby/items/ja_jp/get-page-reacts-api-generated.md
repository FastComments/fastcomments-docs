ページのカスタムリアクション数を取得します。オプションでリアクションしたユーザーも含められます。

## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | query | はい |  |
| urlId | string | query | はい |  |
| includeUserInfo | string | query | いいえ | "public" は非公開プロフィールのユーザーを除外し、"include-private" はそれらを含めます。 |

## レスポンス

戻り値: [`GetPageReactsAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_page_reacts_api_response.rb)

## 例

[inline-code-attrs-start title = 'get_page_reacts の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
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
url_id = 'url_id_example' # String | 
opts = {
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | \"public\" は非公開プロフィールのユーザーを除外し、\"include-private\" はそれらを含めます。
}

begin
  
  result = api_instance.get_page_reacts(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_page_reacts: #{e}"
end
[inline-code-end]