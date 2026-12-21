[api-resource-header-start name = 'Page'; route = 'GET /api/v1/pages'; creditsCost = 1; creditsVary = true; api-resource-header-end]

फिलहाल आप केवल अपने खाते से जुड़े सभी पेज (या `/by-url-id` के माध्यम से एकल पेज) ही फ़ेच कर सकते हैं। यदि आप अधिक सूक्ष्म खोज चाहते हैं, तो [हमसे संपर्क करें](https://fastcomments.com/auth/my-account/help)।

लागत लौटाए गए पेजों की संख्या पर आधारित है, जो प्रति `1000 लौटाए गए पेजों पर 1 क्रेडिट` है, न्यूनतम `1` के साथ।

यह एंडपॉइंट हर पेज को एक ही प्रतिक्रिया में लौटाता है, बिना पेजिनेशन के। यदि आपको कई पेजों के लिए कमेंट काउंट चाहिए, उदाहरण के लिए उन्हें आर्टिकल सूची पर दिखाने के लिए, तो [बल्क कमेंट काउंट एंडपॉइंट](/guide-comment-count-widgets.html#comment-count-apis) का उपयोग करें: यह एक ही कॉल में 2,000 `urlId` मानों के लिए काउंट लौटाता है और कोई API क्रेडिट उपयोग नहीं करता।

[inline-code-attrs-start title = 'Pages cURL उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/pages?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Pages रिक्वेस्ट संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesRequestQueryParams {
    tenantId: string
    API_KEY: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Pages रिस्पॉन्स संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PagesResponse {
    status: 'success' | 'failed'
    /** विफलता पर शामिल। **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** विफलता पर शामिल। **/
    reason?: string
    pages: Page[]
}
[inline-code-end]

#### उपयोगी सुझाव

`Comment` API को एक `urlId` की आवश्यकता होती है। आप पहले `Pages` API को कॉल कर सकते हैं, यह देखने के लिए कि आपके लिए उपलब्ध `urlId` मान कैसे दिखते हैं।