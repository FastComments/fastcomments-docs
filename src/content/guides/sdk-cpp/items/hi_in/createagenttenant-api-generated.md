बिना मानवीय साइनअप के AI एजेंट के लिए एक नया ट्रायल खाता बनाता है। इसे कॉल करने के लिए किसी API key की आवश्यकता नहीं है।

प्रतिक्रिया (response) में tenant id, एक API key शामिल है जो REST API और MCP server के विरुद्ध तुरंत काम करती है, और एक claim URL। Claim URL उस व्यक्ति को दें जिसके लिए आप काम कर रहे हैं: FastComments में लॉग इन होने के दौरान इसे खोलने पर खाता उससे जुड़ जाता है। Unclaimed खाते, और उनकी keys, बनाए जाने के 72 घंटे बाद हटा दिए जाते हैं। Claim होने तक, खाते पर मानक ट्रायल सीमाएँ लागू होती हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| createAgentTenantBody | CreateAgentTenantBody | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateAgentTenantResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'createAgentTenant उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
auto body = std::make_shared<CreateAgentTenantBody>();
body->setName(u"Acme Support Team");
body->setDomain(u"support.acme.com");
body->setEmail(u"agent@acme.com");

api->createAgentTenant(body).then([](std::shared_ptr<CreateAgentTenantResponse> result) {
    if (result->getTenantId()) {
        std::wcout << u"Tenant created: " << result->getTenantId().get() << std::endl;
    }
}).wait();
```

> **नोट:** ऊपर दिए गए response mutator/accessor नाम (जैसे `getTenantId`) आपके जनरेट किए गए SDK के अनुसार भिन्न हो सकते हैं — कृपया अपनी स्थानीय `CreateAgentTenantResponse` क्लास परिभाषा से सत्यापित करें।
[inline-code-end]