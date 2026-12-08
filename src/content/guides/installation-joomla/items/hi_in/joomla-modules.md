पैकेज चार मॉड्यूल प्रकार इंस्टॉल करता है। जब तक आप नहीं करते, तब तक Joomla इन्हें किसी पेज पर नहीं रखता है।

| मॉड्यूल | विवरण |
|---|---|
| **FastComments - Widget** | किसी भी पेज पर टिप्पणियाँ, लाइव चैट, कोलैब चैट या इमेज चैट। |
| **FastComments - Recent Comments** | आपकी साइट भर की नवीनतम टिप्पणियाँ। |
| **FastComments - Recent Discussions** | नवीनतम चर्चा गतिविधि वाले पेज। |
| **FastComments - Top Pages** | आपके सबसे अधिक टिप्पणी किए गए पेज। |

## एक मॉड्यूल जोड़ें

1. `Content > Site Modules` पर जाएँ और `New` पर क्लिक करें।
2. `FastComments - ...` मॉड्यूल में से एक चुनें।
3. एक टेम्पलेट पोज़िशन चुनें, जैसे साइडबार।
4. **Menu Assignment** और **Access** का उपयोग करके चुनें कि यह किन पेजों पर दिखे और कौन इसे देख सके।
5. सहेजें।

मॉड्यूल प्लगइन के Tenant ID, क्षेत्र और SSO सेटिंग्स का उपयोग करते हैं। Recent Comments, Recent Discussions और Top Pages अपना अलग Tenant ID सेट कर सकते हैं, और Recent Comments तथा Recent Discussions दिखाए जाने वाले आइटमों की संख्या (1 से 50) सेट करते हैं। Advanced टैब में कोर मॉड्यूल के Layout, Module Class और Caching विकल्प होते हैं।

<div class="screenshot white-bg">
    <div class="title">साइडबार में Recent Comments</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-recent-comments.webp" alt="साइडबार में Recent Comments" />
</div>

## Widget मॉड्यूल

<div class="screenshot white-bg">
    <div class="title">Widget मॉड्यूल को पूरी साइट-व्यापी लाइव चैट के रूप में सेट किया गया</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-widget-module.webp" alt="Widget मॉड्यूल को पूरी साइट-व्यापी लाइव चैट के रूप में सेट किया गया" />
</div>

| सेटिंग | विवरण |
|---|---|
| **Widget** | टिप्पणियाँ, लाइव चैट, कोलैब चैट, कोलैब चैट + टिप्पणियाँ, या इमेज चैट। |
| **Thread Identifier** | खाली रखने पर प्रत्येक पेज को अपनी थ्रेड मिलती है: आर्टिकल पेज आर्टिकल की थ्रेड का उपयोग करता है, अन्य पेज अपने URL का। एक मान देने पर मॉड्यूल जिन पेजों पर दिखता है वे सभी उसी थ्रेड को साझा करते हैं, जैसे पूरी साइट-व्यापी लाइव चैट के लिए `site-chat`। |
| **Content Selector** | कोलैब चैट और इमेज चैट के लिए, जिस तत्व से जोड़ना है उसका CSS सिलेक्टर। |

Widget मॉड्यूल FastComments को उन पेजों पर रखता है जिन्हें प्लगइन कवर नहीं करता, जैसे संपर्क पेज, श्रेणी पेज और थर्ड-पार्टी कंपोनेंट। आर्टिकल पेज पर यह आर्टिकल की थ्रेड में एक अलग विजेट जोड़ सकता है, जैसे प्लगइन की टिप्पणियों के बगल में लाइव चैट। यह उसी थ्रेड के लिए कोई विजेट दोहराता नहीं जो पेज पहले से दिखा रहा है, इसलिए उस आर्टिकल पर Comments मॉड्यूल कुछ भी रेंडर नहीं करता जहाँ प्लगइट टिप्पणियाँ दिखा रहा है।