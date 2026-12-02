Strapi 5 में, एक डॉक्यूमेंट हर लोकेल के लिए किसी एंट्री के ड्राफ्ट और प्रकाशित संस्करणों को समूहित करता है, और REST API एक डॉक्यूमेंट को उसके `documentId` से पहचानता है। FastComments थ्रेड ID के रूप में `documentId` का उपयोग करने से एंट्री के slug, शीर्षक, या URL बदलने पर भी कमेंट्स उससे जुड़े रहते हैं।

फ्रंटएंड आमतौर पर किसी एंट्री को उसके slug से लोड करता है। इस गाइड के उदाहरणों में एक कलेक्शन टाइप का उपयोग किया गया है जिसका प्लूरल API ID `articles` है और एक `slug` फ़ील्ड है। इन्हें अपने स्वयं के कंटेंट टाइप और फ़ील्ड के नामों से बदलें।

[inline-code-attrs-start title = 'Slug द्वारा एंट्री खोजें'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

रिस्पॉन्स में मैचिंग एंट्रीज़ `data` ऐरे में होती हैं। प्रत्येक एंट्री में उसका `documentId` शामिल होता है:

[inline-code-attrs-start title = 'रिस्पॉन्स'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

थ्रेड ID के रूप में `data[0].documentId` का उपयोग करें। संख्यात्मक `id` का उपयोग न करें: Strapi 5 में यह एक ही डॉक्यूमेंट के विभिन्न लोकेल्स के बीच भिन्न होता है।

#### REST API तक पहुंच

कंटेंट टाइप डिफ़ॉल्ट रूप से प्राइवेट होते हैं। फ्रंटएंड को एंट्रीज़ पढ़ने की अनुमति देने के लिए, निम्न में से कोई एक काम करें:

- एडमिन पैनल में, Users & Permissions plugin > Roles खोलें, Public रोल को एडिट करें, कंटेंट टाइप के लिए `find` एक्शन सक्षम करें, और Save पर क्लिक करें।
- Settings > Global settings > API Tokens में एक Read-only टोकन बनाएं और उसे `Authorization: Bearer <token>` हेडर में भेजें। टोकन केवल सर्वर-साइड कोड से भेजें ताकि वह ब्राउज़र्स के सामने एक्सपोज़ न हो।

#### प्रकाशित कंटेंट और लोकेल्स

REST API डॉक्यूमेंट्स का प्रकाशित संस्करण लौटाता है जब तक कि रिक्वेस्ट `status=draft` सेट न करे। ड्राफ्ट और प्रकाशित संस्करण दोनों के लिए `documentId` समान होता है।

एक डॉक्यूमेंट के सभी लोकेल्स एक ही `documentId` साझा करते हैं, इसलिए किसी एंट्री का हर लोकेल एक ही कमेंट थ्रेड दिखाता है। प्रत्येक लोकेल के लिए अलग थ्रेड रखने के लिए, दोनों मानों को जोड़ें, उदाहरण के लिए `documentId + '-' + locale`।

#### Strapi 4

Strapi 4 में, REST API रिस्पॉन्स में `documentId` शामिल नहीं होता। प्रत्येक एंट्री में एक संख्यात्मक `id` होता है और उसके फ़ील्ड `attributes` के अंतर्गत नेस्टेड होते हैं। थ्रेड ID के रूप में `data[0].id` का उपयोग करें और फ़ील्ड `data[0].attributes` से पढ़ें।