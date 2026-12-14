आप जो चाहते हैं और उन्हें ब्राउज़र, सर्वर, या API SDK के माध्यम से प्राप्त करना चाहते हैं, उसके आधार पर काउंट प्राप्त करने के लिए कुछ endpoints हैं।

## सार्वजनिक कमेंट काउंट

आप ऊपर दिए गए widgets या उनके द्वारा उपयोग किए जाने वाले APIs का उपयोग करके सार्वजनिक कमेंट काउंट प्राप्त कर सकते हैं। ये APIs 2019 से अपरिवर्तित हैं और कभी नहीं बदलेंगे।

[inline-code-attrs-start title = 'Single Count Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

यह इस तरह की एक संरचना लौटाएगा:

[inline-code-attrs-start title = 'Single Count Endpoint Response'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

`postfix` प्रॉपर्टी हमेशा शामिल रहती है।

[inline-code-attrs-start title = 'Bulk Count Endpoint'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

यह इस तरह की एक संरचना लौटाएगा:

[inline-code-attrs-start title = 'Bulk Count Endpoint Response'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

`counts` ऑब्जेक्ट केवल उन पेजों के लिए भरा जाता है जिनके पास काउंट होते हैं, इसलिए `counts` में मौजूद न होने वाले `urlId` को शून्य कमेंट मानें। `counts` में प्रत्येक कुंजी बिल्कुल वैसे ही `urlId` है जैसा आपने भेजा था। `translations` मैप हमेशा मौजूद रहता है क्योंकि इसका उपयोग widget के लिए किया जाता है।

आप प्रति कॉल 2,000 `urlIds` तक का अनुरोध कर सकते हैं। इससे अधिक वाले अनुरोध `too-many-ids` कोड के साथ `422` लौटाते हैं। अधिक पेजों के लिए काउंट प्राप्त करने के लिए, उन्हें कई कॉल में विभाजित करें।

बल्क endpoint पेजों की सूची के लिए काउंट दिखाने का सबसे अच्छा तरीका है, जैसे कि एक आलेख सूचकांक या श्रेणी पेज। एक कॉल पूरी सूची को कवर करती है, ब्राउज़र से या आपके सर्वर से। किसी API key की आवश्यकता नहीं है।

### क्रेडिट्स

सार्वजनिक काउंट endpoints को किया गया प्रत्येक कॉल एक Small Widget Credit का उपयोग करता है, और कोई API क्रेडिट नहीं। एक बल्क कॉल चाहे जितने `urlIds` शामिल हों, एक क्रेडिट का उपयोग करती है, इसलिए 50 आलेखों की सूची के लिए काउंट एक बल्क कॉल में प्राप्त करने की लागत 50 के बजाय 1 क्रेडिट होती है।

### सार्वजनिक Endpoint व्यवहार / कैशिंग

सार्वजनिक endpoints में ट्रैफ़िक के उछालों को संभालने के लिए 60-सेकंड की कैशिंग प्रणाली है। आंतरिक रूप से यह सर्वर पर मेमोरी में प्रति-थ्रेड LRU कैश है, इसलिए जब लोग बहुत सारे कमेंट छोड़ रहे हों तो आप काउंट में हल्का बदलाव देख सकते हैं (अस्थायी रूप से ऊपर जाकर फिर नीचे आना)।

सार्वजनिक endpoints हमेशा *कुल* कमेंट काउंट लौटाते हैं, न कि रूट कमेंट काउंट।

### सर्वर-साइड APIs / SDK

अपने सर्वर से कमेंट प्राप्त करने का तरीका [Pages API](/guide-api.html#page-structure) को कॉल करना और पेज ऑब्जेक्ट प्राप्त करना है, जिसमें कुल कमेंट काउंट और रूट कमेंट काउंट शामिल है। हम SDKs प्रदान करते हैं जो आपको API अनुरोध को मैन्युअल रूप से बनाए बिना इस API को कॉल करने की अनुमति देते हैं, और टाइप किए गए रिटर्न मान प्रदान करते हैं।

`GET /api/v1/pages/by-url-id` एकल पेज लौटाता है। `GET /api/v1/pages` आपके खाते के हर पेज को एक ही प्रतिक्रिया में लौटाता है, बिना pagination के, इसलिए कई पेजों वाली साइट पर यह काउंट रेंडर करने के लिए नहीं बल्कि कभी-कभार पूर्ण सिंक के लिए है। एक साथ कई पेजों के लिए काउंट दिखाने के लिए, ऊपर दिए गए बल्क काउंट endpoint का उपयोग करें।