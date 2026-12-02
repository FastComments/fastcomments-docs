यह उदाहरण Next.js App Router और [FastComments Next.js लाइब्रेरी](/guide-lib-nextjs.html), `fastcomments-nextjs` का उपयोग करता है, जो React 18 या 19 के साथ Next.js 13 से 16 को सपोर्ट करती है।

[inline-code-attrs-start title = 'FastComments Next.js लाइब्रेरी इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

नीचे दिया गया पेज `/blog/[slug]` रूट के लिए एक सर्वर कंपोनेंट है। यह मानता है कि ब्लॉग पोस्ट `blog` स्लग वाले फ़ोल्डर में स्टोरीज़ हैं, इसलिए किसी पोस्ट का पूरा स्लग `blog/<slug>` होता है। यह `StoryblokBlock` के साथ स्टोरी कंटेंट रेंडर करता है और फिर कमेंट विजेट को, स्टोरी UUID को `urlId` के रूप में उपयोग करते हुए:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID शामिल करता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

उदाहरण पर टिप्पणियाँ:

- `FastComments` कंपोनेंट स्वयं `'use client'` घोषित करता है, इसलिए इसे बिना रैपर के सर्वर कंपोनेंट से रेंडर किया जा सकता है।
- Storyblok API क्लाइंट इस पेज पर केवल सर्वर पर चलता है, इसलिए एक्सेस टोकन ब्राउज़र को नहीं भेजा जाता और `STORYBLOK_DELIVERY_API_TOKEN` को `NEXT_PUBLIC_` प्रीफ़िक्स की आवश्यकता नहीं होती।
- `key` प्रॉप React को एक नया विजेट माउंट करने के लिए कहती है जब पाठक एक स्टोरी से दूसरी स्टोरी पर नेविगेट करता है।
- `params` Next.js 15 और बाद के संस्करणों में एक प्रॉमिस है। Next.js 13 और 14 में यह एक साधारण ऑब्जेक्ट है, और उस पर `await` वही ऑब्जेक्ट लौटाता है।
- EU क्षेत्र के खातों के लिए, `FastComments` कंपोनेंट में `region="eu"` जोड़ें। यह सेटिंग Storyblok स्पेस के क्षेत्र से स्वतंत्र है।

कमेंट विजेट नोटिफिकेशन ईमेल और मॉडरेशन पेज के लिए लिंक के रूप में वर्तमान पेज URL का उपयोग करता है। कमेंट्स को किसी भिन्न URL से लिंक करने के लिए, एक `url` प्रॉप पास करें। देखें [कमेंट्स पेजों और आर्टिकल्स से कैसे जुड़े होते हैं](/guide-customizations-and-configuration.html#url-id)।

उन React एप्लिकेशनों के लिए जो Next.js का उपयोग नहीं करते, [React लाइब्रेरी](/guide-lib-react.html) `FastCommentsCommentWidget` कंपोनेंट प्रदान करती है, जो वही `tenantId` और `urlId` प्रॉप्स लेती है।

संपादकों को यह चुनने की सुविधा देने के लिए कि किन स्टोरीज़ में कमेंट्स हैं और विजेट स्टोरी में कहाँ दिखाई देता है, विजेट को ब्लॉक से रेंडर करें, जैसा कि [संपादकों के लिए FastComments ब्लॉक जोड़ें](#storyblok-fastcomments-block) में वर्णित है।