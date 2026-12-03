ספירות תגובות מותאמות אישית עבור דף, באופן אופציונלי כולל את המשתמשים שהגיבו.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| urlId | string | query | כן |  |
| includeUserInfo | string | query | לא | "public" משמיט משתמשים עם פרופילים פרטיים, "include-private" כולל אותם. |

## תשובה

מחזיר: `GetPageReactsAPIResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getPageReacts'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | \"public\" משמיט משתמשים עם פרופילים פרטיים, \"include-private\" כולל אותם.

try {
    final result = api_instance.getPageReacts(tenantId, urlId, includeUserInfo);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getPageReacts: $e\n');
}
[inline-code-end]