## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | path | כן |  |
| urlId | string | query | כן |  |
| sso | string | query | לא |  |
| includeUserInfo | string | query | לא | כאשר מוגדר, מחזיר את המשתמשים שאהבו את העמוד (תמונות פרופיל ושמות משתמש). מתקבל רק הערך "public", המשמיט פרופילים פרטיים. |

## תשובה

מחזיר: [`GetV1PageLikes`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_v1_page_likes.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_v1_page_likes'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'

api_instance = FastCommentsClient::PublicApi.new
tenant_id = 'tenant_id_example' # String | 
url_id = 'url_id_example' # String | 
opts = {
  sso: 'sso_example', # String | 
  include_user_info: FastCommentsClient::PageReactIncludeUserInfo::PUBLIC # PageReactIncludeUserInfo | כאשר מוגדר, מחזיר את המשתמשים שאהבו את העמוד (תמונות פרופיל ושמות משתמש). מתקבל רק הערך \"public\", המשמיט פרופילים פרטיים.
}

begin
  
  result = api_instance.get_v1_page_likes(tenant_id, url_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling PublicApi->get_v1_page_likes: #{e}"
end
[inline-code-end]