किसी URL को एक कमेंट इवेंट (REST hook subscribe) के लिए सब्सक्राइब करता है। उसी URL को उसी इवेंट और डोमेन के लिए दोबारा सब्सक्राइब करने पर मौजूदा सब्सक्रिप्शन वापस आता है। डिलीवरी HMAC साइन की जाती हैं, webhooks गाइड देखें; लेगेसी `token` हेडर कभी भी API सब्सक्रिप्शन को नहीं भेजा जाता।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| createWebhookParams | CreateWebhookParams | हाँ |  |

## प्रतिक्रिया

रिटर्न: [`CreateWebhookResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreateWebhookResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'createWebhook उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreateWebhookParams params;
params.url = utility::string_t(U("https://mysite.com/api/fastcomments-webhook"));
params.event = utility::string_t(U("new-comment"));

api->createWebhook(utility::string_t(U("my-tenant-123")), params)
    .then([](std::shared_ptr<CreateWebhookResponse> response) {
        if (response) {
            utility::cout_t << U("Webhook created: ")
                            << response->id << std::endl;
        }
    })
    .wait();
[inline-code-end]