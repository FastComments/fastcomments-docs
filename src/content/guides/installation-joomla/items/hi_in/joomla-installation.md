FastComments Joomla एक्सटेंशन Joomla आर्टिकल्स में रियल-टाइम कमेंट्स, लाइव चैट, कोलैब चैट और इमेज चैट जोड़ता है। यह Joomla 4.4, 5 और 6 के साथ काम करता है। Joomla 3 साइटों के लिए, K2 आइटम्स पर कमेंट्स शामिल करने के लिए, [Joomla 3 और K2](#joomla-3-and-k2) देखें।

यह एक्सटेंशन एक सिंगल पैकेज है जो इंस्टॉल करता है:

- **Content - FastComments**, एक प्लगइन जो आर्टिकल्स में कमेंट विजेट और आर्टिकल लिस्ट में कमेंट काउंट जोड़ता है
- **FastComments - Widget**, एक मॉड्यूल जो किसी भी पेज पर कमेंट्स, लाइव चैट, कोलैब चैट या इमेज चैट रखता है
- **FastComments - Recent Comments**, **Recent Discussions** और **Top Pages** मॉड्यूल्स
- एक शेयर्ड लाइब्रेरी जिसका उपयोग प्लगइन और मॉड्यूल्स करते हैं

<div class="screenshot white-bg">
    <div class="title">Joomla आर्टिकल के नीचे कमेंट्स</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-comments.webp" alt="Joomla आर्टिकल के नीचे कमेंट्स" />
</div>

## पैकेज इंस्टॉल करें

1. [नवीनतम रिलीज़](https://github.com/FastComments/fastcomments-joomla/releases/latest) से `pkg_fastcomments-<version>.zip` डाउनलोड करें। पैकेज ZIP का उपयोग करें, "Source code" आर्काइव्स का नहीं, जो इंस्टॉल करने योग्य नहीं हैं।
2. Joomla एडमिनिस्ट्रेटर में, `System > Install > Extensions` पर जाएं।
3. `Upload Package File` टैब पर, ZIP डालें।

इंस्टॉलर Joomla और PHP वर्ज़न जांचता है, पैकेज के सभी भाग इंस्टॉल करता है, और प्लगइन सक्षम करता है। पुष्टि संदेश प्लगइन सेटिंग्स से लिंक करता है।

## अपडेट्स

पैकेज FastComments अपडेट सर्वर रजिस्टर करता है। नए वर्ज़न `System > Update > Extensions` के अंतर्गत दिखाई देते हैं और किसी अन्य Joomla अपडेट की तरह इंस्टॉल होते हैं। सेटिंग्स अपडेट्स के दौरान बनी रहती हैं।

<sup>ध्यान दें!</sup> एक्सटेंशन केवल Joomla कोर पर निर्भर करता है। इंस्टॉल करने के लिए कोई अन्य एक्सटेंशन या लाइब्रेरी नहीं हैं।