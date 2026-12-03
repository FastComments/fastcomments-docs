किसी URL को एक कमेंट इवेंट (REST hook subscribe) के लिए सब्सक्राइब करता है। उसी इवेंट और डोमेन के लिए उसी URL को फिर से सब्सक्राइब करने पर मौजूदा सब्सक्रिप्शन वापस आता है। डिलीवरी HMAC से साइन की जाती हैं, webhooks गाइड देखें; लेगेसी `token` हेडर API सब्सक्रिप्शन को कभी नहीं भेजा जाता।

## पैरामीटर

| नाम | प्रकार | स्थान | आवश्यक | विवरण |
|------|------|----------|----------|-------------|
| tenantId | string | query | हाँ |  |

## प्रतिक्रिया

रिटर्न: `CreateWebhookResponse`

## उदाहरण

[inline-code-attrs-start title = 'createWebhook उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';
// TODO Configure API key authorization: api_key
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKey = 'YOUR_API_KEY';
// uncomment below to setup prefix (e.g. Bearer) for API key, if needed
//defaultApiClient.getAuthentication<ApiKeyAuth>('api_key').apiKeyPrefix = 'Bearer';

final api_instance = DefaultApi();
final tenantId = tenantId_example; // String | 
final createWebhookParams = CreateWebhookParams(); // CreateWebhookParams | 

try {
    final result = api_instance.createWebhook(tenantId, createWebhookParams);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createWebhook: $e\n');
}
[inline-code-end]