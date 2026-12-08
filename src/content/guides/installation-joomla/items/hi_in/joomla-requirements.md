- Joomla 4.4 या बाद का संस्करण, जिसमें Joomla 5 और 6 शामिल हैं
- Joomla 4.4 पर PHP 7.4 या बाद का संस्करण, और Joomla 5 तथा 6 पर PHP 8.1 या बाद का संस्करण, जैसा कि Joomla स्वयं को आवश्यक है
- एक [FastComments](https://fastcomments.com) खाता। Secure SSO, page sync और author emails के लिए आपके API Secret की भी आवश्यकता होती है।

Joomla 3.9 और 3.10 के लिए, इसके बजाय [Joomla 3 package](#joomla-3-and-k2) का उपयोग करें।

यह एक्सटेंशन केवल Joomla core पर निर्भर करता है। स्क्रिप्ट्स Joomla के Web Asset Manager के माध्यम से लोड होती हैं और कोई inline scripts नहीं होते, इसलिए विजेट एक सख्त Content Security Policy के अंतर्गत भी काम करता है।

एक `<noscript>` fallback JavaScript के बिना विज़िटरों और क्रॉलरों को सर्वर-रेंडर किए गए कमेंट्स दिखाता है।