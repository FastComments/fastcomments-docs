विज़ुअल एडिटर, Settings > Visual Editor के अंतर्गत सेट किया गया फ्रंटएंड का प्रीव्यू URL, एक iframe में लोड करता है। Storyblok के लिए ज़रूरी है कि प्रीव्यू HTTPS के माध्यम से सर्व किया जाए। FastComments विजेट उस पेज में पब्लिक साइट की तरह ही चलता है, इसलिए यह उसी डोमेन चेक के अधीन होता है।

विज़ुअल एडिटर में विजेट को संभालने के दो तरीके हैं।

#### विज़ुअल एडिटर में विजेट दिखाएँ

अपने FastComments खाते के [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) में प्रीव्यू URL का डोमेन जोड़ें। प्रीव्यू में विजेट पब्लिक पेज के समान ही थ्रेड लोड करता है, क्योंकि दोनों जगहों पर `urlId` स्टोरी का UUID होता है। प्रीव्यू से पोस्ट की गई टिप्पणियाँ उस थ्रेड पर असली टिप्पणियाँ होती हैं।

#### विज़ुअल एडिटर में विजेट छिपाएँ

विज़ुअल एडिटर प्रीव्यू URL में क्वेरी पैरामीटर जोड़ता है, जिनमें `_storyblok` शामिल है, जिसमें संपादित की जा रही स्टोरी की संख्यात्मक ID होती है। फ्रंटएंड इस पैरामीटर की जाँच कर सकता है और विजेट को छोड़ सकता है। [Add a FastComments Block for Editors](#storyblok-fastcomments-block) वाले रूट में, `storyUuid` को छोड़ देने से ब्लॉक कुछ भी रेंडर नहीं करता:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

`searchParams` को पढ़ने से Next.js पेज को बिल्ड समय के बजाय रिक्वेस्ट समय पर रेंडर करता है। यदि प्रीव्यू एक अलग डिप्लॉयमेंट के रूप में चलता है, तो इसके बजाय केवल उस डिप्लॉयमेंट पर सेट किया गया एक environment variable जाँचा जा सकता है, जिससे पब्लिक पेज स्टैटिक बने रहते हैं।

यह उदाहरण केवल टिप्पणी हैंडलिंग दिखाता है। विज़ुअल एडिटर में ड्राफ़्ट कंटेंट लोड करना और लाइव अपडेट [Storyblok की Next.js visual preview गाइड](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview) में कवर किए गए हैं।