हर Sanity दस्तावेज़ का एक `_id` होता है, और दस्तावेज़ बनने के बाद ID को संशोधित नहीं किया जा सकता। `_id` को FastComments थ्रेड ID के रूप में उपयोग करने से दस्तावेज़ के slug, शीर्षक, या URL बदलने पर भी टिप्पणियाँ दस्तावेज़ से जुड़ी रहती हैं।

फ्रंटएंड आमतौर पर दस्तावेज़ को उसके slug द्वारा लोड करता है। इस गाइड के उदाहरण `slug` फ़ील्ड वाले `post` नामक दस्तावेज़ प्रकार का उपयोग करते हैं। इन्हें अपने दस्तावेज़ प्रकार और फ़ील्ड के नामों से बदलें।

`@sanity/client` के साथ एक क्लाइंट बनाएं, उदाहरण के लिए `sanity/client.ts` में। प्रोजेक्ट ID और डेटासेट को अपने Sanity प्रोजेक्ट के मानों से बदलें:

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

GROQ के साथ slug द्वारा दस्तावेज़ को क्वेरी करें और उसका `_id` चुनें:

[inline-code-attrs-start title = 'Slug द्वारा एक Post प्राप्त करें'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### ड्राफ्ट और प्रकाशित `_id`

Sanity एक अप्रकाशित ड्राफ्ट को एक अलग दस्तावेज़ के रूप में संग्रहीत करता है जिसकी ID प्रकाशित ID होती है जिसके आगे `drafts.` उपसर्ग लगा होता है, उदाहरण के लिए `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`। प्रकाशित दस्तावेज़ के `_id` में कोई उपसर्ग नहीं होता। फ्रंटएंड को प्रकाशित `_id` का उपयोग करना चाहिए ताकि ड्राफ्ट और प्रकाशित पृष्ठ एक ही थ्रेड दिखाएं।

- API संस्करण `2025-02-19` और बाद के संस्करणों में, क्वेरीज़ डिफ़ॉल्ट रूप से `published` पर्सपेक्टिव का उपयोग करती हैं और केवल प्रकाशित दस्तावेज़ लौटाती हैं, इसलिए `_id` में कोई उपसर्ग नहीं होता।
- `drafts` पर्सपेक्टिव के साथ, जो प्रीव्यू के लिए उपयोग होती है, `_id` प्रकाशित ID होती है और ड्राफ्ट ID `_originalId` में होती है।
- `raw` पर्सपेक्टिव के साथ, जो `2025-02-19` से पहले के API संस्करणों के लिए डिफ़ॉल्ट है, एक प्रमाणित क्वेरी प्रकाशित दस्तावेज़ों के साथ ड्राफ्ट दस्तावेज़ भी लौटा सकती है। `createClient` में `perspective: 'published'` सेट करें, या FastComments को पास करने से पहले `_id` से `drafts.` उपसर्ग हटा दें।