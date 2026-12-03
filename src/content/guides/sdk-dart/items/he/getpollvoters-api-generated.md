מי הצביע לאיזו אפשרות. סקרים אנונימיים לעולם לא מחזירים תשובה, וסקרים הפתוחים למנהלים בלבד מחזירים תשובה רק עבור מנהל או מנחה.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | path | כן |  |
| commentId | string | path | כן |  |
| urlId | string | query | לא |  |
| page | integer | query | לא |  |
| search | string | query | לא |  |
| sso | string | query | לא |  |

## תגובה

מחזיר: `GetPollVoterNamesSuccessResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getPollVoters'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final urlId = urlId_example; // String | 
final page = 56; // int | 
final search = search_example; // String | 
final sso = sso_example; // String | 

try {
    final result = api_instance.getPollVoters(tenantId, commentId, GetPollVotersOptions(urlId: urlId, page: page, search: search, sso: sso));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getPollVoters: $e\n');
}
[inline-code-end]