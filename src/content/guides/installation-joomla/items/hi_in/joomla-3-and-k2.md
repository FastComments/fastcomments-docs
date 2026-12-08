जो साइटें अभी भी Joomla 3.9 या 3.10 पर चल रही हैं, उनके लिए एक अलग पैकेज, FastComments for Joomla 3 उपलब्ध है। इसमें Joomla 4.4 और बाद के संस्करणों के पैकेज जैसी ही सुविधाएँ, सेटिंग्स और थ्रेड आइडेंटिफ़ायर होते हैं, और यह K2 आइटम्स पर K2 के अपने कमेंट्स को भी बदल देता है।

इसे Joomla 3.9 या 3.10 और PHP 5.6 या बाद के संस्करण की आवश्यकता होती है। K2 वैकल्पिक है।

## Joomla 3 पैकेज इंस्टॉल करें

1. [नवीनतम Joomla 3 रिलीज़](https://github.com/FastComments/fastcomments-joomla-legacy/releases/latest) से `pkg_fastcomments-joomla3-<version>.zip` डाउनलोड करें।
2. Joomla एडमिनिस्ट्रेटर में, `Extensions > Manage > Install` में जाएँ और ZIP अपलोड करें।
3. पुष्टि संदेश में दिए लिंक से **Content - FastComments** की सेटिंग्स पर जाएँ, अपनी Tenant ID दर्ज करें, और सेव करें।

यह पैकेज **Content - FastComments** प्लगइन, एक **K2 - FastComments** प्लगइन, और वही चार मॉड्यूल इंस्टॉल करता है। इंस्टॉल के समय दोनों प्लगइन सक्रिय रहते हैं। नए संस्करण `Extensions > Manage > Update` के अंतर्गत दिखाई देते हैं।

## K2 आइटम्स

K2 इंस्टॉल होने पर, FastComments प्रत्येक K2 आइटम पर K2 के अपने कमेंट्स के स्थान पर दिखाई देता है, और कमेंट काउंट K2 लिस्टिंग्स में दिखते हैं। K2 प्लगइन **Content - FastComments** की सेटिंग्स का उपयोग करता है, और प्रत्येक श्रेणी तथा आइटम के लिए K2 के अपने **Comments** विकल्पों का पालन करता है: जिस आइटम पर कमेंट बंद हैं, उस पर कोई विजेट और कोई काउंट नहीं दिखता। पेज सिंक और लेखक ईमेल K2 आइटम्स के लिए भी वैसे ही काम करते हैं जैसे आर्टिकल्स के लिए।

**Content - FastComments** का **K2** टैब प्रत्येक आइटम का थ्रेड आइडेंटिफ़ायर सेट करता है। **Item ID**, जो डिफ़ॉल्ट है, थ्रेड का नाम केवल K2 आइटम ID के आधार पर रखता है, जैसे `9263`। Disqus और JComments K2 प्लगइन भी वही आइडेंटिफ़ायर उपयोग करते हैं। **k2-item-ID** इसका नाम `k2-item-9263` रखता है।

## Disqus से K2 कमेंट्स मूव करना

यदि आपके K2 आइटम्स ने Disqus प्लगइन का उपयोग किया था, तो **K2 Thread Identifier** को **Item ID** पर ही रखें। फिर अपने FastComments खाते में [Import](https://fastcomments.com/auth/my-account/manage-data/import) के अंतर्गत अपना Disqus एक्सपोर्ट इंपोर्ट करें और **Use Disqus Identifiers instead of page URLs** चुनें। तब प्रत्येक K2 आइटम अपने पुराने Disqus कमेंट्स दिखाएगा।

## Joomla 4.4 या बाद के संस्करण में अपग्रेड करना

साइट का कोर Joomla 4.4 में अपग्रेड होने के बाद भी Joomla 3 पैकेज काम करता रहता है, और Joomla तब `System > Update > Extensions` के अंतर्गत Joomla 4.4 और बाद के लिए पैकेज ऑफ़र करता है। आप इसे [डाउनलोड](https://github.com/FastComments/fastcomments-joomla/releases/latest) करके Joomla 3 पैकेज के ऊपर भी इंस्टॉल कर सकते हैं। यह प्लगइन सेटिंग्स को बनाए रखता है, और आर्टिकल्स अपने थ्रेड आइडेंटिफ़ायर और कमेंट्स बनाए रखते हैं।

<sup>ध्यान दें!</sup> K2 केवल Joomla 3 पर चलता है, इसलिए अपग्रेड से पहले K2 आइटम्स को एक नया घर चाहिए, जैसे Joomla आर्टिकल्स। किसी आइटम को मूव करने के बाद उसके कमेंट्स बनाए रखने के लिए, नए आर्टिकल का **Thread Identifier** आइटम के पुराने आइडेंटिफ़ायर पर सेट करें।

सोर्स कोड और रिलीज़ [github.com/FastComments/fastcomments-joomla-legacy](https://github.com/FastComments/fastcomments-joomla-legacy) पर उपलब्ध हैं।