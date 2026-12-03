## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं। |
| limit | integer | query | नहीं | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने लॉग छोड़ने हैं। |
| order | string | query | नहीं | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)। |
| after | integer | query | नहीं |  |
| before | integer | query | नहीं |  |
| username | string | query | नहीं | केवल इस उपयोगकर्ता नाम द्वारा किए गए इवेंट लौटाएँ। |
| ip | string | query | नहीं | केवल इस IP पते से इवेंट लौटाएँ। |
| crudType | string | query | नहीं | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login। |
| resourceName | string | query | नहीं | केवल इस संसाधन के इवेंट लौटाएँ, जैसे User या Moderator। |
| targetId | string | query | नहीं | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है। |
| target | string | query | नहीं | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे उपयोगकर्ता नाम या ईमेल। |
| includeManagedTenants | boolean | query | नहीं | उन टेनेंट के इवेंट भी लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है। |

## प्रतिक्रिया

लौटाता है: `GetAuditLogsResponse`

## उदाहरण

[inline-code-attrs-start title = 'getAuditLogs उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | वह टेनेंट जिसके लिए ऑडिट लॉग पढ़ने हैं।
final limit = 56; // int | कितने लॉग लौटाने हैं। अधिकतम 10000, डिफ़ॉल्ट 1000।
final skip = 56; // int | पेजिंग के लिए कितने लॉग छोड़ने हैं।
final order = ; // SORTDIR | इवेंट समय पर सॉर्ट दिशा। डिफ़ॉल्ट DESC (नवीनतम पहले)।
final after = 789; // int | 
final before = 789; // int | 
final username = username_example; // String | केवल इस उपयोगकर्ता नाम द्वारा किए गए इवेंट लौटाएँ।
final ip = ip_example; // String | केवल इस IP पते से इवेंट लौटाएँ।
final crudType = crudType_example; // String | केवल इस प्रकार के इवेंट लौटाएँ: c, r, u, d, या login।
final resourceName = resourceName_example; // String | केवल इस संसाधन के इवेंट लौटाएँ, जैसे User या Moderator।
final targetId = targetId_example; // String | केवल वे इवेंट लौटाएँ जिनकी प्रभावित वस्तु की यह id है।
final target = target_example; // String | प्रभावित वस्तु के लेबल पर केस-असंवेदनशील सबस्ट्रिंग मैच, जैसे उपयोगकर्ता नाम या ईमेल।
final includeManagedTenants = true; // bool | उन टेनेंट के इवेंट भी लौटाएँ जिन्हें यह टेनेंट प्रबंधित करता है।

try {
    final result = api_instance.getAuditLogs(tenantId, GetAuditLogsOptions(limit: limit, skip: skip, order: order, after: after, before: before, username: username, ip: ip, crudType: crudType, resourceName: resourceName, targetId: targetId, target: target, includeManagedTenants: includeManagedTenants));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getAuditLogs: $e\n');
}
[inline-code-end]