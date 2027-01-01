Wagtail पेज एडिटर में एक कमेंट्स फीचर शामिल है। एडिटर इसका उपयोग पेज के फ़ील्ड पर नोट्स छोड़ने और एडमिन में एक-दूसरे को जवाब देने के लिए करते हैं। ये कमेंट्स साइट के विज़िटर्स को नहीं दिखाए जाते, और ये FastComments से संबंधित नहीं होते। दोनों को एक ही साइट पर उपयोग किया जा सकता है।

एडमिन कमेंट्स डिफ़ॉल्ट रूप से सक्षम होते हैं। इन्हें एक Django सेटिंग द्वारा नियंत्रित किया जाता है:

[inline-code-attrs-start title = 'Wagtail एडमिन कमेंट्स बंद करें'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

इस सेटिंग का FastComments विजेट पर कोई प्रभाव नहीं पड़ता। FastComments कमेंट्स को आपके [FastComments अकाउंट](https://fastcomments.com/auth/my-account) में मॉडरेट किया जाता है, Wagtail एडमिन में नहीं।