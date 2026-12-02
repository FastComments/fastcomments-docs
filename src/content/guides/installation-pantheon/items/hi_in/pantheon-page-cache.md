Pantheon का Global CDN पूरे पेज कैश करता है। FastComments इसके साथ बिना किसी कैश नियम या एक्सक्लूज़न के काम करता है, WordPress और Drupal दोनों पर।

#### Anonymous Visitors

WordPress प्लगइन और Drupal मॉड्यूल एक कंटेनर एलिमेंट और एक स्क्रिप्ट आउटपुट करते हैं जो `cdn.fastcomments.com` से लोड होती है और `FastCommentsUI` को कॉल करती है। कमेंट्स विज़िटर के ब्राउज़र में लोड होते हैं, HTML में रेंडर नहीं होते। पेज में मौजूद विजेट कॉन्फ़िगरेशन किसी पेज के हर anonymous विज़िटर के लिए समान होती है, इसलिए कैश किए गए पेज सभी anonymous विज़िटर्स के लिए सही रहते हैं, और नए कमेंट्स कैश क्लियर किए बिना दिखाई देते हैं।

Drupal मॉड्यूल अपने आउटपुट में `user` कैश कॉन्टेक्स्ट और `config:fastcomments.settings` कैश टैग भी जोड़ता है, ताकि Drupal का अपना रेंडर कैश विजेट को प्रति यूज़र वैरिएट करे और मॉड्यूल सेटिंग्स सेव होने पर उसे इनवैलिडेट करे।

#### Logged-In Users और SSO

SSO सक्षम होने पर, पेज के HTML में लॉग-इन यूज़र का SSO पेलोड होता है। Global CDN उन रिक्वेस्ट्स को कैश नहीं करता जिनमें सेशन कुकी होती है। Pantheon की कैश-बस्टिंग कुकी पैटर्न की सूची में शामिल हैं ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, जो Drupal की `SESS` और `SSESS` सेशन कुकीज़ से मैच करता है।
- `wordpress[A-Za-z0-9_]*`, जो WordPress की `wordpress_logged_in_` कुकी से मैच करता है।

लॉग-इन यूज़र्स की रिक्वेस्ट्स कैश को बायपास करती हैं, इसलिए SSO पेलोड कभी कैश किए गए पेज में स्टोर नहीं होता और न ही किसी अन्य विज़िटर को सर्व किया जाता है। कुकी सूची Pantheon द्वारा पूरे प्लेटफ़ॉर्म के लिए सेट की जाती है और प्रति साइट बदली नहीं जा सकती।

#### Clearing the Cache

किसी एनवायरनमेंट पर FastComments को सक्षम, कॉन्फ़िगर या हटाने के बाद उसका कैश क्लियर करें:

- Site Dashboard में, एनवायरनमेंट खोलें और `Clear Caches` पर क्लिक करें। इससे एनवायरनमेंट के कैश और Global CDN क्लियर हो जाते हैं।
- Terminus के साथ:

[inline-code-attrs-start title = 'Live कैश क्लियर करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

डैशबोर्ड से Live पर डिप्लॉय करते समय, `Clear Caches` विकल्प डिप्लॉय के हिस्से के रूप में कैश क्लियर करता है। FastComments डैशबोर्ड में किए गए विजेट कस्टमाइज़ेशन के लिए कैश क्लियर करने की आवश्यकता नहीं होती, क्योंकि विजेट उन्हें ब्राउज़र में लोड करता है।