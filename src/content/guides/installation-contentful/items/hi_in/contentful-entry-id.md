हर Contentful एंट्री की अपनी `sys.id` प्रॉपर्टी में एक अनूठी ID होती है। Contentful की `sys` प्रॉपर्टीज़ को एडिट नहीं किया जा सकता, इसलिए जब एडिटर एंट्री का slug, शीर्षक, या कोई अन्य फ़ील्ड बदलता है, तब भी ID वही रहती है। `sys.id` को FastComments को `urlId` के रूप में पास करने से एंट्री का कमेंट थ्रेड एंट्री से जुड़ा रहता है, चाहे उसका slug या साइट का URL स्ट्रक्चर बदल जाए।

इस गाइड के उदाहरण Contentful की JavaScript लाइब्रेरी, `contentful`, का उपयोग करते हैं, जो Node.js और ब्राउज़र दोनों में चलती है:

[inline-code-attrs-start title = 'Contentful लाइब्रेरी इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

निम्नलिखित मॉड्यूल एक Content Delivery API क्लाइंट बनाता है और slug के आधार पर एक ब्लॉग पोस्ट एंट्री खोजता है। यह मानता है कि `blogPost` ID वाले कंटेंट टाइप में एक `slug` फ़ील्ड है। स्पेस ID और Content Delivery API एक्सेस टोकन एनवायरनमेंट वेरिएबल्स से पढ़े जाते हैं।

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` एक कलेक्शन लौटाता है जिसकी `items` ऐरे में मैचिंग एंट्रीज़ होती हैं। हर एंट्री में एक `sys` ऑब्जेक्ट होता है, जिसमें ID होती है, और एक `fields` ऑब्जेक्ट होता है जिसमें कंटेंट टाइप के फ़ील्ड्स के मान होते हैं। ऊपर लौटाई गई एंट्री के लिए, कमेंट थ्रेड ID `entry.sys.id` है, उदाहरण के लिए `5PeGS2SoZGSa4GuiQsigQu`।

इस क्वेरी पर लागू होने वाली Content Delivery API की आवश्यकताएँ:

- `content_type` आवश्यक है जब भी क्वेरी `fields` पर फ़िल्टर करती है।
- इक्वालिटी फ़िल्टर `'fields.slug': slug` लॉन्ग टेक्स्ट फ़ील्ड्स (API टाइप `Text`) पर काम नहीं करता। slug फ़ील्ड एक शॉर्ट टेक्स्ट फ़ील्ड (API टाइप `Symbol`) होना चाहिए।