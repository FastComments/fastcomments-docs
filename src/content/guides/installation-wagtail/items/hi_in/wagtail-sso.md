Secure SSO के साथ, आपकी Django साइट पर साइन-इन किए हुए विज़िटर अपने साइट खाते से टिप्पणी करते हैं। [FastComments Django package](/guide-lib-django.html) सर्वर पर साइन किया हुआ SSO डेटा बनाता है और एक टेम्पलेट टैग के साथ विजेट आउटपुट करता है।

यह पैकेज Django 4.2, 5.0, 5.1, और 5.2 को सपोर्ट करता है और Python 3.10 या बाद के संस्करण की आवश्यकता रखता है। Wagtail 8.1 Django 5.2, 6.0, और 6.1 को सपोर्ट करता है, इसलिए Wagtail 8.1 के साथ यह पैकेज उन प्रोजेक्ट्स पर लागू होता है जो Django 5.2 का उपयोग करते हैं। अन्य Django संस्करणों पर, [Secure SSO documentation](/guide-customizations-and-configuration.html#sso-secure) में वर्णित अनुसार अपने स्वयं के सर्वर कोड में SSO डेटा जनरेट करें।

#### Comments टेम्पलेट में पैकेज का उपयोग करें

[package documentation](/guide-lib-django.html) में वर्णित अनुसार पैकेज इंस्टॉल करें और `fastcomments_django` को `INSTALLED_APPS` में जोड़ें। फिर अपनी सेटिंग्स फ़ाइल में कॉन्फ़िगरेशन जोड़ें:

[inline-code-attrs-start title = 'FastComments सेटिंग्स'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import os

FASTCOMMENTS = {
    "TENANT_ID": os.environ["FASTCOMMENTS_TENANT_ID"],
    "API_KEY": os.environ["FASTCOMMENTS_API_KEY"],
    "SSO": {
        "ENABLED": True,
        "MODE": "secure",
    },
}
[inline-code-end]

`API_KEY` आपका [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) है। इसे टेम्पलेट या JavaScript में आउटपुट न करें।

`includes/fastcomments.html` की सामग्री को टेम्पलेट टैग से बदलें:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags fastcomments %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    {% fastcomments url_id=page.pk|stringformat:"s" url=page_url pageTitle=page.title %}
{% endif %}
[inline-code-end]

विजेट के लॉगिन और लॉगआउट लिंक `login` और `logout` नाम के Django URL पैटर्न का उपयोग करते हैं। यदि आपका प्रोजेक्ट अन्य URL का उपयोग करता है, तो `SSO` सेटिंग्स में `LOGIN_URL` और `LOGOUT_URL` सेट करें।

यह टैग रिक्वेस्ट से साइन-इन किए हुए यूज़र को पढ़ता है। Wagtail एडमिन खाते Django यूज़र होते हैं, इसलिए एडमिन में साइन-इन किया हुआ एडिटर सार्वजनिक साइट पर भी उसी खाते से टिप्पणी करता है।

डिफ़ॉल्ट रूप से, पैकेज Django यूज़र की प्राथमिक कुंजी को FastComments यूज़र ID के रूप में उपयोग करता है। पैकेज दस्तावेज़ीकरण बताता है कि ID, नाम, और अवतार को अन्य फ़ील्ड्स से कैसे मैप करें। लॉन्च से पहले ID चुनें, क्योंकि बाद में इसे बदलने से यूज़र अपनी मौजूदा टिप्पणियों से अलग हो जाते हैं।

इस टेम्पलेट का आउटपुट साइन-इन किए हुए यूज़र का डेटा रखता है। इसे कैश किए गए टेम्पलेट फ़्रैगमेंट के अंदर न रखें और न ही ऐसे पेज कैश से सर्व करें जो यूज़र्स के बीच साझा किया गया हो।