केवल विजेट कोड शामिल करने वाला एक टेम्पलेट बनाएं, ताकि कई पेज प्रकार इसका उपयोग कर सकें। `wagtail start mysite` से बनाए गए प्रोजेक्ट में, प्रोजेक्ट-व्यापी टेम्पलेट `mysite/templates/` में होते हैं। निम्नलिखित सामग्री के साथ `mysite/templates/includes/fastcomments.html` बनाएं:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

`demo` को अपने टेनेंट ID से बदलें, जो आपके [FastComments अकाउंट के कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

यदि आपका FastComments अकाउंट EU क्षेत्र में है, तो स्क्रिप्ट को `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` से लोड करें और कॉन्फ़िगरेशन ऑब्जेक्ट में `region: 'eu'` जोड़ें।

#### टेम्पलेट में मान

- `page.pk` पेज की ID है। इसका उपयोग [urlId](/guide-customizations-and-configuration.html#url-id) के रूप में किया जाता है, जो कमेंट थ्रेड की पहचान करता है। पेज का स्लैग बदलने पर भी थ्रेड पेज से जुड़ा रहता है।
- `fullpageurl` पेज का पूर्ण URL आउटपुट करता है। FastComments इसका उपयोग नोटिफिकेशन ईमेल और मॉडरेशन लिंक में करता है।
- `page.title` थ्रेड के साथ संग्रहीत किया जाता है ताकि मॉडरेशन टूल्स में उपयोग हो सके।

`stringformat:"s"` फ़िल्टर ID को संख्या फ़ॉर्मेटिंग के बिना आउटपुट करता है। Django की `USE_THOUSAND_SEPARATOR` सेटिंग सक्षम होने पर, `{{ page.pk }}` को `1,234` के रूप में रेंडर किया जा सकता है, जो थ्रेड की पहचान बदल देगा। `escapejs` फ़िल्टर कोट्स और अन्य वर्णों को एस्केप करता है ताकि कोई शीर्षक या URL JavaScript स्ट्रिंग को तोड़ न सके।

#### साइट होस्टनाम

Wagtail साइट रिकॉर्ड के `Hostname` और `Port` से पूर्ण URL बनाता है, जिसे Wagtail एडमिन में `Settings` → `Sites` के अंतर्गत संपादित किया जाता है। एक नए Wagtail प्रोजेक्ट में होस्टनाम `localhost` वाला एक साइट रिकॉर्ड होता है। होस्टनाम को अपने डोमेन पर सेट करें, और यदि साइट HTTPS का उपयोग करती है तो पोर्ट को `443` पर सेट करें। किसी अन्य पोर्ट के साथ, Wagtail उन URL को जनरेट करता है जो `http://` से शुरू होते हैं।

Wagtail किसी ऐसे पेज के लिए कोई URL नहीं लौटाता जो किसी साइट रिकॉर्ड से संबंधित नहीं है। उस स्थिति में टेम्पलेट `url` को छोड़ देता है।

#### प्रीव्यू

जब कोई संपादक किसी पेज का प्रीव्यू देखता है तो Wagtail `request.is_preview` को true पर सेट करता है, और टेम्पलेट प्रीव्यू में विजेट आउटपुट नहीं करता। एक नए पेज, जिसे सेव नहीं किया गया है, की अभी कोई ID नहीं होती, इसलिए उसके प्रीव्यू में लोड करने के लिए कोई थ्रेड नहीं होता। विजेट की जांच के लिए प्रकाशित पेज का उपयोग करें।