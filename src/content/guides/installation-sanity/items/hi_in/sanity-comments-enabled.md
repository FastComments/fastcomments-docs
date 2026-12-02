दस्तावेज़ प्रकार (document type) पर एक boolean फ़ील्ड एडिटर्स को अलग-अलग दस्तावेज़ों के लिए कमेंट बंद करने की सुविधा देता है। फ्रंटएंड इस फ़ील्ड को पढ़ता है और केवल तब विजेट रेंडर करता है जब कमेंट सक्षम (enabled) हों।

#### स्कीमा में फ़ील्ड जोड़ें

अपने Studio प्रोजेक्ट में दस्तावेज़ प्रकार की स्कीमा में एक `commentsEnabled` फ़ील्ड जोड़ें:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // title और slug जैसे मौजूदा फ़ील्ड
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` फ़ील्ड जोड़े जाने के बाद Studio में बनाए गए दस्तावेज़ों पर इसे `true` सेट करता है। मौजूदा दस्तावेज़ों में `commentsEnabled` कुंजी तब तक नहीं होती जब तक कोई एडिटर फ़ील्ड सेट न करे, और GROQ गायब कुंजी के लिए `null` लौटाता है।

#### फ्रंटएंड में फ़ील्ड जाँचें

GROQ प्रोजेक्शन में फ़ील्ड जोड़ें:

[inline-code-attrs-start title = 'GROQ क्वेरी'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

चरण 2 के Next.js पेज में, `FastComments` कंपोनेंट केवल तब रेंडर करें जब फ़ील्ड `false` न हो:

[inline-code-attrs-start title = 'शर्त के आधार पर रेंडरिंग'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी tenant ID रखता है। अन्यथा, `demo` को अपनी tenant ID से बदलें।

जाँच `!== false` का उपयोग करती है ताकि जिन दस्तावेज़ों में फ़ील्ड का कोई मान नहीं है, वे भी कमेंट दिखाएँ। इसके बजाय बिना मान वाले दस्तावेज़ों पर कमेंट छिपाने के लिए, `post.commentsEnabled === true` का उपयोग करें।

विजेट छिपाने से दस्तावेज़ के मौजूदा कमेंट डिलीट नहीं होते। जब फ़ील्ड वापस `true` सेट किया जाता है, तो वे फिर से दिखाए जाते हैं।