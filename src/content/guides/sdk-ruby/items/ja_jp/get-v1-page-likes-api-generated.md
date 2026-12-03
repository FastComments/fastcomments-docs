## パラメータ

| 名前 | 型 | 場所 | 必須 | 説明 |
|------|------|----------|----------|-------------|
| tenantId | string | path | はい |  |
| urlId | string | query | はい |  |
| sso | string | query | いいえ |  |
| includeUserInfo | string | query | いいえ | 設定すると、ページに「いいね」したユーザー(アバターとユーザー名)を返します。「public」のみ受け付けます。非公開プロフィールは除外されます。 |

## レスポンス

戻り値: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v1_page_likes.rb)

## 例

[inline-code-attrs-start title = 'get_v1_page_likes の例'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | 設定すると、ページに「いいね」したユーザー(アバターとユーザー名)を返します。「public」のみ受け付けます。非公開プロフィールは除外されます。
}

begin
  
  result = api_instance.get_v1_page_likes(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v1_page_likes: #{e}"
end
[inline-code-end]