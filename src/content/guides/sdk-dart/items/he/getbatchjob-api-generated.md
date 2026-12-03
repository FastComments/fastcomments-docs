סטטוס, התקדמות ובסיום - התוצאה של משימת אצווה אחת.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| id | string | path | כן |  |

## תגובה

מחזיר: `GetBatchJobAPIResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getBatchJob'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO הגדרת הרשאת מפתח API: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// בטל את ההערה למטה כדי להגדיר קידומת (למשל Bearer) למפתח API, במידת הצורך
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final id = id_example; // String | 

try {
    final result = api_instance.getBatchJob(tenantId, id);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJob: $e\n');
}
[inline-code-end]