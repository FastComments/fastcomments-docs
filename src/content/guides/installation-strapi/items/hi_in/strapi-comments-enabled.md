कंटेंट टाइप पर एक Boolean फ़ील्ड एडिटर्स को अलग-अलग एंट्रीज़ के लिए कमेंट्स बंद करने की सुविधा देता है। फ्रंटएंड इस फ़ील्ड को पढ़ता है और केवल तब विजेट रेंडर करता है जब कमेंट्स सक्षम हों।

#### Content-Type Builder में फ़ील्ड जोड़ें

Content-Type Builder केवल तब उपलब्ध होता है जब Strapi डेवलपमेंट मोड में चल रहा हो।

1. Content-Type Builder खोलें और कलेक्शन टाइप चुनें, उदाहरण के लिए Article।
2. Add another field पर क्लिक करें और Boolean चुनें।
3. नाम के रूप में `commentsEnabled` दर्ज करें। एडवांस्ड सेटिंग्स में, डिफ़ॉल्ट मान `true` सेट करें।
4. Finish पर क्लिक करें, फिर Save पर क्लिक करें।

Content-Type Builder इस फ़ील्ड को कंटेंट टाइप की `schema.json` फ़ाइल में लिखता है, उदाहरण के लिए `src/api/article/content-types/article/schema.json`। यह एट्रिब्यूट सीधे उस फ़ाइल में भी जोड़ा जा सकता है:

[inline-code-attrs-start title = 'schema.json एट्रिब्यूट'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### फ्रंटएंड में फ़ील्ड जांचें

REST API एंट्री के अन्य फ़ील्ड्स के साथ यह फ़ील्ड भी लौटाता है। चरण 2 के Next.js पेज में, `FastComments` कंपोनेंट को केवल तब रेंडर करें जब फ़ील्ड `false` न हो:

[inline-code-attrs-start title = 'कंडीशनल रेंडरिंग'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID रखता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

जांच `!== false` का उपयोग करती है ताकि बिना मान वाली एंट्रीज़, जैसे फ़ील्ड जोड़े जाने से पहले बनाई गई एंट्रीज़, भी कमेंट्स दिखाती रहें।

विजेट छिपाने से एंट्री के मौजूदा कमेंट्स डिलीट नहीं होते। जब फ़ील्ड वापस `true` सेट किया जाता है, तो वे फिर से दिखाई देते हैं।