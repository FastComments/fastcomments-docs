टेम्पलेट से HTML रेंडर करने वाले फ्रंटएंड, या जो FastComments फ्रेमवर्क लाइब्रेरी का उपयोग नहीं करते, वे FastComments VanillaJS स्क्रिप्ट के साथ विजेट लोड कर सकते हैं। टेम्पलेट स्टोरी का `uuid` विजेट कंटेनर पर `data-story-uuid` एट्रिब्यूट में लिखता है, और स्क्रिप्ट इसे `urlId` के रूप में विजेट को पास करती है।

निम्नलिखित कोड उस टेम्पलेट में जोड़ें जो स्टोरी रेंडर करता है, उस स्थान पर जहाँ कमेंट्स दिखाई देने चाहिए। `STORY_UUID` को उस टेम्पलेट एक्सप्रेशन से बदलें जो स्टोरी का `uuid` आउटपुट करता है।

[inline-code-attrs-start title = 'Storyblok FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID शामिल करता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

EU क्षेत्र के खातों के लिए, स्क्रिप्ट को `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` से लोड करें और कॉन्फ़िगरेशन ऑब्जेक्ट में `region: 'eu'` जोड़ें।

एकल-पृष्ठ एप्लिकेशन (SPA) में जो ब्राउज़र में स्टोरीज़ फ़ेच करती है, एट्रिब्यूट से पढ़ने के बजाय `story.uuid` को सीधे `urlId` को पास करें। `@storyblok/api-client` Chrome, Edge, Firefox, और Safari के वर्तमान संस्करणों का समर्थन करता है।

FastComments के पास अन्य फ्रंटएंड फ्रेमवर्क के लिए भी लाइब्रेरीज़ हैं। उनमें से प्रत्येक एक `urlId` विकल्प स्वीकार करता है जो स्टोरी UUID को उसी तरह लेता है:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)