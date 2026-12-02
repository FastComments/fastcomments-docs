एंट्री टेम्पलेट खोलें और निम्नलिखित कोड वहीं जोड़ें जहाँ कमेंट्स दिखाई देने चाहिए, आमतौर पर एंट्री बॉडी के बाद।

[inline-code-attrs-start title = 'Craft CMS एंट्री टेम्पलेट स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

`demo` को अपने tenant ID से बदलें, जो [आपके FastComments अकाउंट में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

यदि टेम्पलेट `{% extends %}` के साथ एक लेआउट को extend करता है, तो कोड को उस `{% block %}` के अंदर रखें जो पेज कंटेंट आउटपुट करता है। Twig किसी दूसरे टेम्पलेट को extend करने वाले टेम्पलेट को blocks के बाहर कंटेंट आउटपुट करने की अनुमति नहीं देता।

यह स्निपेट इन एंट्री प्रॉपर्टीज़ का उपयोग करता है:

- `entry.id`: एंट्री का element ID। इसे [urlId](/guide-customizations-and-configuration.html#url-id) के रूप में उपयोग किया जाता है, ताकि जब एंट्री का slug या सेक्शन का `Entry URI Format` बदले, तब भी थ्रेड एंट्री से जुड़ा रहे।
- `entry.url`: एंट्री का पूरा URL। FastComments इसका उपयोग नोटिफिकेशन ईमेल और मॉडरेशन पेज से एंट्री को लिंक करने के लिए करता है।
- `entry.title`: एंट्री का शीर्षक, जो मॉडरेशन टूल्स में उपयोग के लिए थ्रेड के साथ संग्रहीत होता है।

`e('js')` फ़िल्टर मानों को escape करता है ताकि शीर्षक या URL में मौजूद कोट्स JavaScript स्ट्रिंग को न तोड़ें।

टेम्पलेट सेव करें और सेक्शन से एक एंट्री लोड करें। कमेंट विजेट वहीं दिखाई देगा जहाँ कोड जोड़ा गया था।