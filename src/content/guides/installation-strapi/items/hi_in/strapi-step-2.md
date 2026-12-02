यह चरण Next.js App Router और [FastComments Next.js लाइब्रेरी](/guide-lib-nextjs.html), `fastcomments-nextjs` का उपयोग करता है, जो React 18 या 19 के साथ Next.js 13 से 16 तक समर्थित है। Next.js प्रोजेक्ट में लाइब्रेरी इंस्टॉल करें:

[inline-code-attrs-start title = 'FastComments Next.js लाइब्रेरी इंस्टॉल करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### एंट्री पेज पर विजेट रेंडर करें

यह पेज एक Server Component है। यह slug द्वारा Strapi से एंट्री फ़ेच करता है और एंट्री का `documentId` कमेंट विजेट को `urlId` के रूप में पास करता है। `app/articles/[slug]/page.tsx` बनाएं:

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी tenant ID शामिल करता है। अन्यथा, `demo` को अपनी tenant ID से बदलें।

Next.js ऐप के एनवायरनमेंट में, उदाहरण के लिए `.env.local` में, `STRAPI_URL` और `STRAPI_API_TOKEN` सेट करें। यदि Public रोल के पास `find` अनुमति है, तो `headers` विकल्प हटा दें। `https://example.com/articles/` को अपने आर्टिकल पेजों के सार्वजनिक URL से बदलें।

- `urlId` कमेंट थ्रेड की पहचान करता है। इसे एंट्री के `documentId` पर सेट किया जाता है।
- `url` उस पेज का लिंक है जिसे FastComments नोटिफिकेशन में उपयोग करता है।
- `key` React को एक नया विजेट माउंट करने देता है जब रीडर एक एंट्री से दूसरी एंट्री पर नेविगेट करता है।
- `FastComments` कंपोनेंट स्वयं `'use client'` घोषित करता है, इसलिए इसे बिना रैपर के Server Component से रेंडर किया जा सकता है।

Next.js 14 और इससे पहले के संस्करणों में, `params` एक Promise के बजाय एक साधारण ऑब्जेक्ट है, और उस पर `await` वही ऑब्जेक्ट लौटाता है।

#### EU खाते

यदि आपका FastComments खाता EU क्षेत्र में है, तो `FastComments` कंपोनेंट में `region="eu"` जोड़ें।