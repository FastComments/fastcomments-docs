दिए गए कमेंट्स को विजेट लोकेल में अनुवादित करता है। केवल तब उपलब्ध जब संबंधित विजेट कस्टमाइज़ेशन नियम में Comment Translation को Automatic या Manual पर सेट किया गया हो।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| urlId | string | query | हाँ |  |
| sso | string | query | नहीं |  |
| locale | string | query | नहीं |  |

## प्रतिक्रिया

रिटर्न: `CommentTranslationsResponse`

## उदाहरण

[inline-code-attrs-start title = 'translateComments उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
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