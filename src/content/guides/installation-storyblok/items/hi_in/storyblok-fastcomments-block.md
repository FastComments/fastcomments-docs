रूट की हर स्टोरी पर विजेट रेंडर करने के बजाय, फ्रंटएंड इसे एक ब्लॉक से रेंडर कर सकता है। एडिटर उन स्टोरीज़ में ब्लॉक जोड़ते हैं जिनमें कमेंट्स होने चाहिए, उस स्थिति पर जहाँ कमेंट्स दिखाई देने चाहिए। यह [Add the Widget in Next.js](#storyblok-nextjs) में पेज से `FastComments` कंपोनेंट को बदल देता है।

#### Storyblok में ब्लॉक बनाएँ

1. अपने Storyblok स्पेस में, Block Library खोलें और + New Block चुनें।
2. Nestable ब्लॉक टाइप चुनें।
3. तकनीकी नाम के रूप में `fastcomments` दर्ज करें। इस ब्लॉक को किसी फ़ील्ड की आवश्यकता नहीं है।

इसके बाद एडिटर Visual Editor में ब्लॉक को किसी स्टोरी के blocks फ़ील्ड में जोड़ सकते हैं, जैसे `page` कंटेंट टाइप का `body` फ़ील्ड। API रिस्पॉन्स में, ब्लॉक फ़ील्ड में `component: 'fastcomments'` के साथ दिखाई देता है।

#### फ्रंटएंड में ब्लॉक रेंडर करें

एक ब्लॉक कंपोनेंट को ब्लॉक डेटा प्राप्त होता है, जिसमें स्टोरी UUID शामिल नहीं होता। `StoryblokBlock` `block` के अलावा अन्य सभी props पंजीकृत कंपोनेंट को पास करता है, इसलिए पेज स्टोरी UUID को `storyUuid` prop के रूप में नीचे पास करता है।

ब्लॉक के लिए कंपोनेंट बनाएँ:

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी tenant ID शामिल करता है। अन्यथा, `demo` को अपनी tenant ID से बदलें।

इसे `src/lib/storyblok.js` में पंजीकृत करें। कुंजी ब्लॉक के तकनीकी नाम से मेल खानी चाहिए:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // आपके Storyblok स्पेस का क्षेत्र: eu, us, ap, ca, या cn।
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

`page` कंपोनेंट से उसके `body` फ़ील्ड के ब्लॉक्स को `storyUuid` पास करें:

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

रूट में, टॉप-लेवल `StoryblokBlock` को स्टोरी UUID पास करें, और `FastComments` कंपोनेंट तथा उसका इंपोर्ट हटा दें:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

Storyblok की Next.js गाइड में `page` कंपोनेंट पहले से ही एक `<main>` एलिमेंट रेंडर करता है, इसलिए रूट बिना रैपर के `StoryblokBlock` रिटर्न करता है।

यदि FastComments ब्लॉक किसी अन्य ब्लॉक के अंदर रखा गया है, जैसे एक ग्रिड, तो उस ब्लॉक के कंपोनेंट को भी अपने नेस्टेड `StoryblokBlock` एलिमेंट्स को `storyUuid` पास करना होगा। अन्यथा FastComments ब्लॉक को कोई UUID नहीं मिलता और वह कुछ भी रेंडर नहीं करता।