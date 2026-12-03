## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן | הטננט שעבורו ייקראו יומני ביקורת. |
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

מחזיר: `GetAuditLogsResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getAuditLogs'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | הטננט שעבורו ייקראו יומני ביקורת.
final limit = 56; // int | כמה יומנים להחזיר. מקסימום 10000, ברירת מחדל 1000.
final skip = 56; // int | כמה יומנים לדלג עליהם, לצורך עימוד.
final order = ; // SORTDIR | כיוון המיון לפי זמן האירוע. ברירת מחדל DESC (החדש ביותר ראשון).
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | להחזיר רק אירועים שבוצעו על ידי שם משתמש זה.
final ip = ip_example; // String | להחזיר רק אירועים מכתובת IP זו.
final crudType = crudType_example; // String | להחזיר רק אירועים מסוג זה: c, r, u, d, או login.
final resourceName = resourceName_example; // String | להחזיר רק אירועים עבור משאב זה, למשל User או Moderator.
final targetId = targetId_example; // String | להחזיר רק אירועים שהאובייקט המושפע שלהם הוא בעל מזהה זה.
final target = target_example; // String | התאמת תת-מחרוזת ללא תלות ברישיות על התווית של האובייקט המושפע, למשל שם משתמש או אימייל.
final includeManagedTenants = true; // bool | להחזיר גם אירועים מטננטים שטננט זה מנהל.

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]