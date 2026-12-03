עריכת סקר במקום, תוך שמירה על הספירות שלו: שינוי השאלה, שינוי תווית של אפשרות, סגירה או פתיחה מחדש של הסקר,
או שינוי מי רשאי לראות את המצביעים. האפשרויות ממוענות לפי id - כדי להוסיף, להסיר או לסדר מחדש אותן, יש לשלוח PUT עם הרשימה המלאה.

## פרמטרים

| שם | סוג | מיקום | נדרש | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |
| commentId | string | path | כן |  |

## תשובה

מחזיר: `SavePollResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-patchPoll'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final commentId = commentId_example; // String | 
final commentPollPatch = CommentPollPatch(); // CommentPollPatch | 

try {
    final result = api_instance.patchPoll(tenantId, commentId, commentPollPatch);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->patchPoll: $e\n');
}
[inline-code-end]