הצבעה על סקר, או העברת הצבעה קיימת לאפשרות אחרת. למצביע יש לכל היותר הצבעה אחת לכל סקר, ולכן קריאה חוזרת עבור אותו מצביע מעבירה את הצבעתו במקום להוסיף הצבעה נוספת.

פעולה זו כפופה להגדרות הסקרים של האתר: אם ההצבעה מוגדרת למשתמשים מחוברים בלבד, הצבעה עם `anonUserId` בלבד תידחה, והצבעות אנונימיות מוגבלות בקצב לפי IP לכל סקר.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | query | כן |  |

## תגובה

מחזיר: `CreatePollVoteResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמת createPollVote'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createPollVoteBody = CreatePollVoteBody(); // CreatePollVoteBody | 

try {
    final result = api_instance.createPollVote(tenantId, createPollVoteBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createPollVote: $e\n');
}
[inline-code-end]