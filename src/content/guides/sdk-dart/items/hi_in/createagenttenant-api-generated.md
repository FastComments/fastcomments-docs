AI एजेंट के लिए बिना मानव साइनअप के एक नया ट्रायल खाता बनाता है। इसे कॉल करने के लिए किसी API key की आवश्यकता नहीं है।

प्रतिक्रिया (response) में tenant id, एक ऐसी API key जो REST API और MCP server के विरुद्ध तुरंत काम करती है, और एक claim URL शामिल है। Claim URL उस मानव को दें जिसके लिए आप काम कर रहे हैं: FastComments में लॉग इन होने के दौरान इसे खोलने पर खाता उनसे जुड़ जाता है। बिना claimed खाते, और उनकी keys, बनाए जाने के 72 घंटे बाद हटा दिए जाते हैं। Claim होने तक, खाते पर मानक ट्रायल सीमाएँ लागू होती हैं।

## प्रतिक्रिया (Response)

रिटर्न करता है: `CreateAgentTenantResponse`

## उदाहरण

[inline-code-attrs-start title = 'createAgentTenant उदाहरण'; type = ''; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import 'package:fastcomments_dart/api.dart';

final api_instance = DefaultApi();
final createAgentTenantBody = CreateAgentTenantBody(); // CreateAgentTenantBody | 

try {
    final result = api_instance.createAgentTenant(createAgentTenantBody);
    print(result);
} catch (e) {
    print('Exception when calling DefaultApi->createAgentTenant: $e\n');
}
[inline-code-end]