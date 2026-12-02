व्यक्तिगत एंट्री के लिए संपादकों को कमेंट चालू या बंद करने की सुविधा देने के लिए, कंटेंट टाइप में एक Boolean फ़ील्ड जोड़ें और विजेट रेंडर करने से पहले फ्रंटएंड में इसे चेक करें।

#### कंटेंट मॉडल में फ़ील्ड जोड़ें

1. Contentful वेब ऐप में, Content model टैब पर जाएं और कंटेंट टाइप खोलें, उदाहरण के लिए Blog Post।
2. Add field पर क्लिक करें और Boolean चुनें।
3. नाम के रूप में `Comments Enabled` दर्ज करें और जांचें कि फ़ील्ड ID `commentsEnabled` है।
4. Add and configure पर क्लिक करें। वैकल्पिक रूप से, Default value टैब में एक डिफ़ॉल्ट मान सेट करें। Contentful एंट्री बनाते समय डिफ़ॉल्ट मान उन पर लागू करता है।
5. Confirm पर क्लिक करें, फिर कंटेंट टाइप सहेजने के लिए Save पर क्लिक करें।

#### फ्रंटएंड में फ़ील्ड जांचें

Next.js पेज का निम्नलिखित संस्करण विजेट रेंडर करता है जब तक कि एंट्री का `commentsEnabled` फ़ील्ड `false` न हो। वे एंट्री जो फ़ील्ड के बनने से पहले बनाई गई थीं और उनका कोई मान नहीं है, वे कमेंट दिखाती हैं।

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

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID शामिल करता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

कमेंट केवल उन एंट्री पर दिखाने के लिए जहां संपादक ने फ़ील्ड को `true` सेट किया है, `post.fields.commentsEnabled === true` का उपयोग करें।

विजेट को छिपाने से एंट्री के कमेंट डिलीट नहीं होते। जब फ़ील्ड वापस बदला जाता है, तो मौजूदा थ्रेड फिर से दिखाया जाता है क्योंकि यह अभी भी एंट्री ID के तहत संग्रहीत है।

मौजूदा कमेंट पढ़ने की अनुमति देते हुए नए कमेंट रोकने के लिए, विजेट को छिपाने के बजाय कंपोनेंट को `readonly={true}` पास करें। देखें [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly)।