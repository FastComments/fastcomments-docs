WordPress VIP पेज कैश डिफ़ॉल्ट रूप से `200` प्रतिक्रियाओं को 30 मिनट तक स्टोर करता है ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/))। FastComments विजेट विज़िटर के ब्राउज़र में रेंडर होता है: कैश किए गए HTML में एक `<div id="fastcomments-widget">` एलिमेंट और एक स्क्रिप्ट होती है जो `cdn.fastcomments.com` से लोड होती है (EU अकाउंट्स के लिए `cdn-eu.fastcomments.com`)। उन विज़िटर्स के लिए जो WordPress में लॉग इन नहीं हैं, पेज में मौजूद विजेट कॉन्फ़िगरेशन केवल पोस्ट की पहचान करता है, इसलिए वही कैश किया गया पेज उन सभी को सर्व किया जा सकता है। नई टिप्पणियाँ कैश पर्ज किए बिना दिखाई देती हैं।

#### लॉग इन किए गए उपयोगकर्ता और SSO

जब प्लगइन का SSO विकल्प सक्षम होता है, तो प्रत्येक पेज में लॉग इन किए गए WordPress उपयोगकर्ता के लिए एक SSO पेलोड शामिल होता है। लॉग इन किए गए WordPress उपयोगकर्ताओं के अनुरोध पेज कैश को बायपास करते हैं, इसलिए जिस पेज में किसी एक उपयोगकर्ता का SSO पेलोड है, वह किसी अन्य विज़िटर को सर्व नहीं किया जाता।

यही नियम प्लगइन के सेटअप पेज और उसके REST API अनुरोधों पर भी लागू होता है, जो एडमिनिस्ट्रेटर के लॉगिन कुकी के साथ भेजे जाते हैं।

#### सेटअप के बाद कैश पर्ज करना

FastComments सेटअप पूरा होने से पहले कैश किए गए पेजों में थीम का पिछला कमेंट सेक्शन तब तक दिखाई देता है जब तक उनकी कैश एंट्री समाप्त नहीं हो जाती। विशिष्ट पेजों को तुरंत अपडेट करने के लिए, [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/) में से किसी एक का उपयोग करें:

- WordPress एडमिन टूलबार: लॉग इन करके पोस्ट खोलें और `Purge Page Cache` पर क्लिक करें।
- WordPress एडमिन: `VIP > Purge Cache` में जाएं, `Purge a specific URL` चुनें, और पूरा URL दर्ज करें।
- VIP डैशबोर्ड: एनवायरनमेंट चुनें, `Performance > Cache` में जाएं, प्रति पंक्ति एक करके 4,000 तक URL दर्ज करें, और `Purge` चुनें।
- VIP-CLI: URL को `cache purge-url` को पास करें:

[inline-code-attrs-start title = 'VIP-CLI के साथ पोस्ट पर्ज करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` में पूरी साइट का कैश पर्ज करने का विकल्प भी है। WordPress VIP चेतावनी देता है कि पूर्ण पर्ज से अस्थायी अस्थिरता और प्रदर्शन संबंधी समस्याएँ हो सकती हैं। इसके बिना भी कैश किए गए पेज 30 मिनट के भीतर अपडेट हो जाते हैं।