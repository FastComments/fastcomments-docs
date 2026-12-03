## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן | הטננט שעבורו יש לקרוא יומני ביקורת. |
| limit | integer | query | לא | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000. |
| skip | integer | query | לא | כמה יומנים לדלג עליהם, לצורך עימוד. |
| order | string | query | לא | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון). |
| after | integer | query | לא |  |
| before | integer | query | לא |  |
| username | string | query | לא | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה. |
| ip | string | query | לא | להחזיר רק אירועים מכתובת IP זו. |
| crudType | string | query | לא | להחזיר רק אירועים מסוג זה: c, r, u, d, או login. |
| resourceName | string | query | לא | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator. |
| targetId | string | query | לא | להחזיר רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה. |
| target | string | query | לא | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל. |
| includeManagedTenants | boolean | query | לא | להחזיר גם אירועים מטננטים שטננט זה מנהל. |

## תגובה

מחזיר: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/get_audit_logs_response.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמת get_audit_logs'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# הגדרת הרשאה
FastCommentsClient.configure do |config|
  # הגדרת הרשאת מפתח API: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # הסר את ההערה מהשורה הבאה כדי להגדיר קידומת למפתח ה-API, למשל 'Bearer' (ברירת מחדל nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | הטננט שעבורו יש לקרוא יומני ביקורת.
opts = {
  limit: 56, # Integer | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000.
  skip: 56, # Integer | כמה יומנים לדלג עליהם, לצורך עימוד.
  order: FastCommentsClient::SORTDIR::ASC, # SORTDIR | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון).
  after: 789, # Integer | 
  before: 789, # Integer | 
  username: 'username_example', # String | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה.
  ip: 'ip_example', # String | להחזיר רק אירועים מכתובת IP זו.
  crud_type: 'crud_type_example', # String | להחזיר רק אירועים מסוג זה: c, r, u, d, או login.
  resource_name: 'resource_name_example', # String | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator.
  target_id: 'target_id_example', # String | להחזיר רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה.
  target: 'target_example', # String | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל.
  include_managed_tenants: true # Boolean | להחזיר גם אירועים מטננטים שטננט זה מנהל.
}

begin
  
  result = api_instance.get_audit_logs(tenant_id, opts)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->get_audit_logs: #{e}"
end
[inline-code-end]