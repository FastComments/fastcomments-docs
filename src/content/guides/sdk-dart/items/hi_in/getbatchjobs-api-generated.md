टेनेंट के बैच जॉब (इंपोर्ट, एक्सपोर्ट, पेज माइग्रेशन...), नवीनतम पहले।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |
| type | string | query | नहीं | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages। |
| status | string | query | नहीं | केवल इस स्थिति में जॉब: requested, running, success या failed। |
| skip | integer | query | नहीं | पेजिंग के लिए कितने जॉब छोड़ने हैं। |

## प्रतिक्रिया

रिटर्न: `GetBatchJobsAPIResponse`

## उदाहरण

[inline-code-attrs-start title = 'getBatchJobs उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final type = type_example; // String | केवल इस प्रकार के जॉब, उदाहरण के लिए migrate-pages।
final status = status_example; // String | केवल इस स्थिति में जॉब: requested, running, success या failed।
final skip = 56; // int | पेजिंग के लिए कितने जॉब छोड़ने हैं।

try {
    final result = api_instance.getBatchJobs(tenantId, GetBatchJobsOptions(type: type, status: status, skip: skip));
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->getBatchJobs: $e\n');
}
[inline-code-end]