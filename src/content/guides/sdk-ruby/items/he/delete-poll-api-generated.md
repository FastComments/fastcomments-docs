הסרת הסקר מהתגובה שלו, יחד עם כל ההצבעות שנערכו בו. התגובה עצמה נותרת ללא שינוי.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| commentId | string | path | כן |  |

## תגובה

מחזיר: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/api_empty_response.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-delete_poll'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# הגדרת הרשאה
FastCommentsClient.configure do |config|
  # הגדרת אימות מפתח API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # בטלו את הערה בשורה הבאה כדי להגדיר קידומת למפתח ה-API, למשל 'Bearer' (ברירת מחדל היא nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
comment_id = 'comment_id_example' # String | 

begin
  
  result = api_instance.delete_poll(tenant_id, comment_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->delete_poll: #{e}"
end
[inline-code-end]