यह उदाहरण Next.js App Router और [FastComments Next.js लाइब्रेरी](/guide-lib-nextjs.html), `fastcomments-nextjs` का उपयोग करता है, जो React 18 या 19 के साथ Next.js 13 से 16 तक का समर्थन करती है।

[inline-code-attrs-start title = 'FastComments Next.js लाइब्रेरी इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

नीचे दिया गया पेज `/blog/[slug]` रूट के लिए एक सर्वर कंपोनेंट है। यह पिछले चरण के `getPostBySlug` फ़ंक्शन से एंट्री प्राप्त करता है और एंट्री ID को `urlId` के रूप में उपयोग करके कमेंट विजेट रेंडर करता है:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID रखता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

उदाहरण पर नोट्स:

- `FastComments` कंपोनेंट स्वयं `'use client'` घोषित करता है, इसलिए इसे बिना रैपर के सर्वर कंपोनेंट से रेंडर किया जा सकता है।
- इस पेज पर Contentful क्लाइंट केवल सर्वर पर चलता है, इसलिए एक्सेस टोकन ब्राउज़र को नहीं भेजा जाता और एनवायरनमेंट वेरिएबल्स को `NEXT_PUBLIC_` प्रीफ़िक्स की आवश्यकता नहीं होती।
- `key` प्रॉप React को एक नया विजेट माउंट करने देता है जब पाठक एक एंट्री से दूसरी एंट्री पर नेविगेट करता है।
- Next.js 15 और बाद के संस्करणों में `params` एक प्रॉमिस है। Next.js 13 और 14 में यह एक साधारण ऑब्जेक्ट है, और उस पर `await` करने से वही ऑब्जेक्ट मिलता है।
- EU क्षेत्र के खातों के लिए, कंपोनेंट में `region="eu"` जोड़ें।

कमेंट विजेट नोटिफिकेशन ईमेल और मॉडरेशन पेज के लिंक के रूप में वर्तमान पेज URL का उपयोग करता है। कमेंट्स को किसी भिन्न URL से लिंक करने के लिए, एक `url` प्रॉप पास करें। देखें [कमेंट्स पेजों और आर्टिकल्स से कैसे जुड़े होते हैं](/guide-customizations-and-configuration.html#url-id)।

उन React एप्लिकेशनों के लिए जो Next.js का उपयोग नहीं करती हैं, [React लाइब्रेरी](/guide-lib-react.html) `FastCommentsCommentWidget` कंपोनेंट प्रदान करती है, जो वही `tenantId` और `urlId` प्रॉप्स लेता है।