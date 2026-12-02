PressCACHE, Pagely का NGINX-आधारित पेज कैश है। FastComments विजेट विज़िटर के ब्राउज़र में रेंडर होता है: कैश किए गए HTML में एक `<div id="fastcomments-widget">` एलिमेंट और एक स्क्रिप्ट होती है जो `cdn.fastcomments.com` से लोड होती है (EU खातों के लिए `cdn-eu.fastcomments.com`)। उन विज़िटरों के लिए जो WordPress में लॉग इन नहीं हैं, पेज में मौजूद विजेट कॉन्फ़िगरेशन केवल पोस्ट की पहचान करता है, इसलिए वही कैश किया गया पेज उन सभी को सर्व किया जा सकता है। नई टिप्पणियाँ कैश पर्ज किए बिना दिखाई देती हैं।

#### एक्टिवेशन के बाद कैश पर्ज करना

प्लगइन एक्टिवेट होने से पहले कैश किए गए पेजों में अभी भी थीम का पिछला कमेंट सेक्शन होता है। PressCACHE पोस्ट संशोधित या प्रकाशित होने पर [प्रासंगिक पेजों को स्वचालित रूप से पर्ज करता है](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work), लेकिन प्लगइन एक्टिवेट करने से कोई पोस्ट संशोधित नहीं होती। FastComments सेटअप पूरा होने के बाद एक बार सभी कैश किए गए पेजों को पर्ज करें, Pagely के [पर्ज निर्देशों](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) में दिए गए किसी एक तरीके का उपयोग करके:

- WordPress एडमिन: `Pagely` पर क्लिक करें, फिर `App Dashboard`, और `Purge All Caches + CDN` दबाएँ।
- Atomic कंट्रोल पैनल: बाएँ मेनू में `Apps` पर क्लिक करें, ऐप चुनें, ऐप के नाम के नीचे CDN आइकन पर क्लिक करें, और `Purge Cache` पर क्लिक करें। `Last Purged` तारीख वर्तमान समय पर अपडेट हो जाती है।
- SSH के माध्यम से WP-CLI, साइट की होम डायरेक्टरी से ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Pagely पेज कैश और CDN पर्ज करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### लॉग इन उपयोगकर्ता और SSO

जब प्लगइन का SSO विकल्प सक्षम होता है, तो प्रत्येक पेज में WordPress उपयोगकर्ता के लिए एक SSO पेलोड शामिल होता है जो लॉग इन है। PressCACHE उन विज़िटरों को कैश किए गए पेज सर्व नहीं करता जो WordPress में लॉग इन हैं ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), इसलिए जिस पेज में किसी एक उपयोगकर्ता का SSO पेलोड है, वह किसी अन्य विज़िटर को सर्व नहीं किया जाता।

Pagely [कस्टम कैश कीज़](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules) सेट अप कर सकता है, जिसमें लॉग इन उपयोगकर्ताओं को कैश किए गए पेज सर्व करने वाली कुंजी भी शामिल है। FastComments SSO सक्षम होने के दौरान लॉग इन उपयोगकर्ताओं के लिए पेज कैश करने वाले नियम का उपयोग न करें।

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) साइट की स्टैटिक एसेट्स, जैसे CSS, JavaScript, चित्र और फ़ॉन्ट, डिलीवर करता है। FastComments स्क्रिप्ट और विजेट की API रिक्वेस्ट FastComments सर्वरों पर जाती हैं, साइट के डोमेन पर नहीं, इसलिए PressCDN उन्हें कैश नहीं करता।