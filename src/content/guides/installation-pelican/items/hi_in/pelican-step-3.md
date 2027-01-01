प्रोजेक्ट के रूट फ़ोल्डर से साइट जनरेट करें और लोकल सर्वर शुरू करें:

[inline-code-attrs-start title = 'साइट का प्रीव्यू देखें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

`http://localhost:8000/` पर एक आर्टिकल खोलें। विजेट आर्टिकल के नीचे दिखाई देगा।

`--autoreload` विकल्प कंटेंट, सेटिंग्स फ़ाइल और थीम को मॉनिटर करता है। यह `THEME_TEMPLATES_OVERRIDES` में मौजूद फ़ोल्डरों को मॉनिटर नहीं करता, इसलिए `theme_overrides/article.html` में बदलाव करने के बाद कमांड को पुनः शुरू करें।

#### डेवलपमेंट और प्रोडक्शन में SITEURL

`pelican-quickstart` से बनाए गए प्रोजेक्ट में दो सेटिंग्स फ़ाइलें होती हैं:

- `pelicanconf.py` का उपयोग लोकल डेवलपमेंट के लिए होता है और यह `SITEURL = ""` सेट करता है। तब टेम्पलेट `url` को छोड़ देता है, और विजेट ब्राउज़र में खुले पेज का पता उपयोग करता है।
- `publishconf.py` का उपयोग प्रकाशित साइट के लिए होता है। इस फ़ाइल में `SITEURL` को साइट के पते पर सेट करें, जिसमें `https://` शामिल हो और अंत में स्लैश न हो।

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py`, `pelicanconf.py` से सेटिंग्स इम्पोर्ट करता है, इसलिए `THEME_TEMPLATES_OVERRIDES` को दोहराने की आवश्यकता नहीं है।

`publishconf.py` के साथ साइट का प्रोडक्शन वर्शन जनरेट करें, फिर अपने सामान्य वर्कफ़्लो से `output` फ़ोल्डर को डिप्लॉय करें:

[inline-code-attrs-start title = 'प्रोडक्शन साइट जनरेट करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

किसी आर्टिकल का `urlId` दोनों वर्शन में समान रहता है, इसलिए लोकल प्रीव्यू में पोस्ट की गई टिप्पणियाँ प्रकाशित आर्टिकल की थ्रेड में जुड़ जाती हैं।