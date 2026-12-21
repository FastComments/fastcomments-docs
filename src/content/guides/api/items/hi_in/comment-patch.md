[api-resource-header-start name = 'Comment'; route = 'PATCH /api/v1/comments/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

यह API एंडपॉइंट एकल टिप्पणी अपडेट करने की क्षमता प्रदान करता है।

नोट्स:

- यह API चाहें तो टिप्पणी विजेट को "लाइव" अपडेट कर सकता है (इससे आधारभूत `creditsCost` `1` से `2` हो जाता है)।
  - इससे पृष्ठों के बीच टिप्पणियों का माइग्रेशन "लाइव" हो सकता है (`urlId` बदलकर)।
  - माइग्रेशन पर अतिरिक्त `2` क्रेडिट लगते हैं क्योंकि पृष्ठ पूर्व-गणना किए जाते हैं और यह CPU-गहन कार्य है।
- क्रिएट API के विपरीत, यह API ईमेल प्रदान किए जाने पर भी हमारे सिस्टम में स्वचालित रूप से यूज़र ऑब्जेक्ट नहीं बनाएगा।
- इस API के माध्यम से अपडेट की गई टिप्पणियों की चाहें तो स्पैम जांच भी की जा सकती है।
- अधिकतम टिप्पणी लंबाई जैसी कॉन्फ़िगरेशन, यदि Customization Rule एडमिन पेज के माध्यम से कॉन्फ़िगर की गई है, तो यहाँ भी लागू होगी।
- उपयोगकर्ताओं को उनकी टिप्पणी का टेक्स्ट अपडेट करने की अनुमति देने के लिए, आप बस रिक्वेस्ट बॉडी में `comment` निर्दिष्ट कर सकते हैं। हम परिणामी `commentHTML` जनरेट करेंगे।
  - यदि आप `comment` और `commentHTML` दोनों परिभाषित करते हैं तो हम HTML स्वचालित रूप से जनरेट नहीं करेंगे।
  - यदि उपयोगकर्ता अपने नए टेक्स्ट में मेंशन या हैशटैग जोड़ता है, तो उन्हें अभी भी `POST` API की तरह प्रोसेस किया जाएगा।
- किसी टिप्पणी पर `commenterEmail` अपडेट करते समय, `userId` भी निर्दिष्ट करना सबसे अच्छा है। अन्यथा, आपको यह सुनिश्चित करना होगा कि इस ईमेल वाला उपयोगकर्ता आपके टेनेंट से संबंधित है, नहीं तो रिक्वेस्ट विफल हो जाएगी।
- यदि लक्षित टिप्पणी लॉक है (`isLocked: true`), तो रिक्वेस्ट `code: 'locked'` के साथ अस्वीकार कर दी जाती है। पहले टिप्पणी को अनलॉक करें, उसे अपडेट करें, फिर चाहें तो दोबारा लॉक करें।


[inline-code-attrs-start title = 'न्यूनतम Comment PATCH cURL उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request PATCH \
  --url 'https://fastcomments.com/api/v1/comments/some-comment-id?tenantId=demo&API_KEY=DEMO_API_SECRET&isLive=true' \
  --header 'Content-Type: application/json' \
  --data '{
	"comment": "some-new-comment-text"
}'
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH रिक्वेस्ट संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentPatchQueryParams {
    tenantId: string
    API_KEY: string
	/** अपडेट करने वाला उपयोगकर्ता। चाहें तो यह जांचने के लिए उपयोग किया जा सकता है कि वे टिप्पणी संपादित कर सकते हैं।  **/
    contextUserId?: string
	/** क्या हमें जांचना चाहिए कि नई टिप्पणी स्पैम जैसी दिखती है?  **/
    doSpamCheck?: 'true' | 'false'
	/** क्या टिप्पणी उसी urlId वाले टिप्पणी विजेट के इंस्टेंस देख रहे उपयोगकर्ताओं को "लाइव" दिखाई दे। नोट: क्रेडिट लागत 1 से 2 हो जाती है। **/
    isLive?: 'true' | 'false'
}
[inline-code-end]

[inline-code-attrs-start title = 'Comment PATCH रिस्पॉन्स संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]

interface CommentPatchResponse {
    status: 'success' | 'failed'
    /** विफलता पर शामिल। **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'empty-comment' | 'comment-too-big' | 'hash-tags-readonly' | 'mentions-readonly' | 'invalid-user' | 'unauthorized' | 'invalid-date' | 'invalid-name' | 'invalid-name-is-email' | 'banned' | 'invalid-email' | 'invalid-input' | 'missing-id' | 'not-found' | 'locked'
    /** विफलता पर शामिल। **/
    reason?: string
}
[inline-code-end]