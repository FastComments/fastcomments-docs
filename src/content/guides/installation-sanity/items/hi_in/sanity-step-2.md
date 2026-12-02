यह चरण Next.js App Router और [FastComments Next.js लाइब्रेरी](/guide-lib-nextjs.html), `fastcomments-nextjs` का उपयोग करता है, जो React 18 या 19 के साथ Next.js 13 से 16 को सपोर्ट करती है। Next.js प्रोजेक्ट में लाइब्रेरी और Sanity क्लाइंट इंस्टॉल करें:

[inline-code-attrs-start title = 'पैकेज इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### पोस्ट पेज पर विजेट रेंडर करें

पेज एक Server Component है। यह slug द्वारा Sanity से पोस्ट क्वेरी करता है और पोस्ट की `_id` को `urlId` के रूप में कमेंट विजेट को पास करता है। Step 1 के क्लाइंट का उपयोग करके `app/posts/[slug]/page.tsx` बनाएं:

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID शामिल करता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

यह उदाहरण प्रोजेक्ट रूट में `sanity/client.ts` से क्लाइंट इम्पोर्ट करता है। अपनी क्लाइंट फ़ाइल के स्थान के अनुसार इम्पोर्ट पाथ एडजस्ट करें। `https://example.com/posts/` को अपने पोस्ट पेजों के सार्वजनिक URL से बदलें।

- `urlId` कमेंट थ्रेड की पहचान करता है। इसे पोस्ट की `_id` पर सेट किया जाता है।
- `url` उस पेज का लिंक है जिसे FastComments नोटिफिकेशन में उपयोग करता है।
- `key` React को एक नया विजेट माउंट करने के लिए कहता है जब रीडर एक पोस्ट से दूसरी पोस्ट पर नेविगेट करता है।
- `FastComments` कंपोनेंट स्वयं `'use client'` घोषित करता है, इसलिए इसे बिना रैपर के Server Component से रेंडर किया जा सकता है।

Next.js 14 और पहले के संस्करणों में, `params` एक Promise के बजाय एक साधारण ऑब्जेक्ट है, और उस पर `await` वही ऑब्जेक्ट लौटाता है।

#### EU अकाउंट्स

यदि आपका FastComments अकाउंट EU रीजन में है, तो `FastComments` कंपोनेंट में `region="eu"` जोड़ें।