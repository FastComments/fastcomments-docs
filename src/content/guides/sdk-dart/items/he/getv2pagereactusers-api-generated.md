## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | path | כן |  |
| urlId | string | query | כן |  |
| id | string | query | כן |  |
| sso | string | query | לא |  |

## תגובה

מחזיר: `GetV2PageReactUsersResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getV2PageReactUsers'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final id = id_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getV2PageReactUsers(tenantId, urlId, id, sso);
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReactUsers: $e\n');
}
[inline-code-end]