## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | path | हाँ |  |
| urlId | string | query | हाँ |  |
| sso | string | query | नहीं |  |
| includeUserInfo | string | query | नहीं | सेट करने पर, प्रत्येक react id के लिए उपयोगकर्ता (अवतार और उपयोगकर्ता नाम) लौटाता है। केवल "public" स्वीकार किया जाता है, जो निजी प्रोफ़ाइलों को छोड़ देता है। |

## प्रतिक्रिया

लौटाता है: `GetV2PageReacts`

## उदाहरण

[inline-code-attrs-start title = 'getV2PageReacts उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = PublicApi();
final tenantId = tenantId_example; // String | 
final urlId = urlId_example; // String | 
final sso = sso_example; // String | 
final includeUserInfo = ; // PageReactIncludeUserInfo | सेट करने पर, प्रत्येक react id के लिए उपयोगकर्ता (अवतार और उपयोगकर्ता नाम) लौटाता है। केवल \"public\" स्वीकार किया जाता है, जो निजी प्रोफ़ाइलों को छोड़ देता है।

try {
    final result = api_instance.getV2PageReacts(tenantId, urlId, GetV2PageReactsOptions(sso: sso, includeUserInfo: includeUserInfo));
    print(result);
} catch (e) {
    print('Exception when calling PublicApi->getV2PageReacts: $e\n');
}
[inline-code-end]