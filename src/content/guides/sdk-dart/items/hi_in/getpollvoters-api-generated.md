किस विकल्प पर किसने वोट किया। गुमनाम (Anonymous) पोल कभी उत्तर नहीं देते, केवल-एडमिन पोल केवल एडमिन या मॉडरेटर के लिए उत्तर देते हैं।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| commentId | string | path | हाँ |  |
| urlId | string | query | नहीं |  |
| page | integer | query | नहीं |  |
| search | string | query | नहीं |  |
| sso | string | query | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: `GetPollVoterNamesSuccessResponse`

## उदाहरण

[inline-code-attrs-start title = 'getPollVoters उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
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