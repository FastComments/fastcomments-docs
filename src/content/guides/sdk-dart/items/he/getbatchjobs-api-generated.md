עבודות האצווה של הדייר (ייבוא, ייצוא, העברות דפים...), מהחדש לישן.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| type | string | query | לא | רק עבודות מהסוג הזה, לדוגמה migrate-pages. |
| status | string | query | לא | רק עבודות בסטטוס הזה: requested, running, success או failed. |
| skip | integer | query | לא | כמה עבודות לדלג עליהן, לצורך עימוד. |

## תשובה

מחזיר: `GetBatchJobsAPIResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getBatchJobs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | רק עבודות מהסוג הזה, לדוגמה migrate-pages.
final status = status_example; // String | רק עבודות בסטטוס הזה: requested, running, success או failed.
final skip = 56; // int | כמה עבודות לדלג עליהן, לצורך עימוד.

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]