उपयोग में आने वाले क्रेडेंशियल की पहचान करता है: वह टेनेंट जिससे यह संबंधित है और, OAuth टोकन के मामले में, वह उपयोगकर्ता जिसने इसे अधिकृत किया।
इंटीग्रेशन इसका उपयोग कनेक्शन का परीक्षण करने और उसे लेबल देने के लिए करते हैं।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`GetMeResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/GetMeResponse.h)

## उदाहरण

[inline-code-attrs-start title = 'getMe उदाहरण'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
api->getMe(utility::string_t(U("my-tenant-123")))
    .then([](std::shared_ptr<GetMeResponse> response) {
        if (response) {
            ucout << U("Current user retrieved successfully.") << std::endl;
        }
    })
    .wait();
[inline-code-end]