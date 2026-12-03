מתוזמן עבודת אצווה שמבטלת כל העברה (migration) מתוך עבודת migrate-pages אחת, מהחדש לישן. זמין למשך 90 יום.
רשומות שהשתנו מאז ההעברה נשארות ללא שינוי, כך שעריכה מאוחרת לעולם לא נדרסת.
יש לבצע Polling ל-GET /api/v1/batch-jobs/{batchJobId} עבור מספרי השחזורים/הדילוגים.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| undoId | string | path | כן |  |

## תגובה

מחזיר: [`QueuePageMigrationJobAPIResponse`](https://github.com/FastComments/fastcomments-ruby/blob/master/client/lib/fastcomments-client/models/queue_page_migration_job_api_response.rb)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-undo_page_migrations'; type = 'ruby'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
require 'time'
require 'fastcomments-client'
# setup authorization
FastCommentsClient.configure do |config|
  # Configure API key authorization: api_key
  config.api_key['x-api-key'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['x-api-key'] = 'Bearer'
end

api_instance = FastCommentsClient::DefaultApi.new
tenant_id = 'tenant_id_example' # String | 
undo_id = 'undo_id_example' # String | 

begin
  
  result = api_instance.undo_page_migrations(tenant_id, undo_id)
  p result
rescue FastCommentsClient::ApiError => e
  puts "Error when calling DefaultApi->undo_page_migrations: #{e}"
end
[inline-code-end]