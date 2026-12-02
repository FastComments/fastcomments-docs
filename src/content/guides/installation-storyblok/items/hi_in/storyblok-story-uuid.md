Content Delivery API हर स्टोरी के लिए दो पहचानकर्ता (identifiers) लौटाती है:

- `uuid`: स्पेस में स्टोरी का यूनिक पहचानकर्ता, उदाहरण के लिए `a3b5c7d9-1234-4f56-8a90-bcdef1234567`।
- `id`: पुराना (legacy) संख्यात्मक स्टोरी ID। Storyblok इसे मौजूदा इंटीग्रेशन्स के लिए API रिस्पॉन्स में रखता है और नए प्रोजेक्ट्स के लिए `uuid` की सिफारिश करता है।

FastComments `urlId` के रूप में स्टोरी का `uuid` उपयोग करें। स्टोरी के `full_slug` में उसके पैरेंट फ़ोल्डर का पाथ शामिल होता है, इसलिए जब कोई एडिटर स्लैग एडिट करता है या स्टोरी को किसी अन्य फ़ोल्डर में ले जाता है, तो यह बदल जाता है। `uuid` स्लैग या फ़ोल्डर पर निर्भर नहीं करता, इसलिए URL बदलने पर भी कमेंट थ्रेड स्टोरी से जुड़ा रहता है।

Storyblok का वर्तमान Next.js सेटअप Content Delivery API के लिए `@storyblok/api-client` पैकेज और ब्लॉक्स रेंडर करने के लिए `@storyblok/react` का उपयोग करता है:

[inline-code-attrs-start title = 'Storyblok पैकेजेस इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API क्लाइंट `src/lib/storyblok.js` में बनाया जाता है, जैसा कि Storyblok की Next.js गाइड में है:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // आपके Storyblok स्पेस का रीजन: eu, us, ap, ca, या cn।
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` किसी स्टोरी का फुल स्लैग, संख्यात्मक ID, या UUID लेता है, और `data` तथा `error` प्रॉपर्टीज़ वाला एक ऑब्जेक्ट लौटाता है। स्टोरी `data.story` में होती है, और उसका UUID `data.story.uuid` होता है:

[inline-code-attrs-start title = 'स्टोरी UUID पढ़ें'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` स्टोरी का प्रकाशित (published) संस्करण लौटाता है। `version: 'draft'` का अनुरोध करने के लिए प्रीव्यू एक्सेस टोकन आवश्यक है।

पुराने `storyblok-js-client` पैकेज का उपयोग करने वाले प्रोजेक्ट्स को `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })` से वही स्टोरी ऑब्जेक्ट `data.story` में मिलता है।