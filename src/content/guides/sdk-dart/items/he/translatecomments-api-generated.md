מתרגם את התגובות הנתונות לשפת הווידג'ט. זמין רק כאשר כלל ההתאמה האישית של הווידג'ט מוגדר עם תרגום תגובות כ-Automatic או Manual.

## פרמטרים

| שם | סוג | מיקום | חובה | תיאור |
|------|------|----------|----------|-------------|
| tenantId | string | path | כן |  |
| urlId | string | query | כן |  |
| sso | string | query | לא |  |
| locale | string | query | לא |  |

## תגובה

מחזיר: `CommentTranslationsResponse`

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-translateComments'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final commentTranslationsRequest = CommentTranslationsRequest(); // CommentTranslationsRequest | 
final sso = sso_example; // String | 
final locale = locale_example; // String | 

try {
    final result = api_instance.translateComments(tenantId, urlId, commentTranslationsRequest, TranslateCommentsOptions(sso: sso, locale: locale));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->translateComments: $e\n');
}
[inline-code-end]