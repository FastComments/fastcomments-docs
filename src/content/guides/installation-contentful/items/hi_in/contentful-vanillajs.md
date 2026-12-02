टेम्पलेट से HTML रेंडर करने वाले फ्रंटएंड, या जो FastComments फ्रेमवर्क लाइब्रेरी का उपयोग नहीं करते, वे FastComments VanillaJS स्क्रिप्ट के साथ विजेट लोड कर सकते हैं। टेम्पलेट एंट्री का `sys.id` विजेट कंटेनर पर `data-entry-id` एट्रिब्यूट में लिखता है, और स्क्रिप्ट इसे `urlId` के रूप में विजेट को पास करती है।

एंट्री रेंडर करने वाले टेम्पलेट में, जिस स्थान पर कमेंट्स दिखने चाहिए, निम्नलिखित जोड़ें। `ENTRY_ID` को उस टेम्पलेट एक्सप्रेशन से बदलें जो एंट्री का `sys.id` आउटपुट करता है।

[inline-code-attrs-start title = 'Contentful FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID रखता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

EU क्षेत्र के खातों के लिए, स्क्रिप्ट को `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` से लोड करें और कॉन्फ़िगरेशन ऑब्जेक्ट में `region: 'eu'` जोड़ें।

सिंगल-पेज एप्लिकेशन में जो ब्राउज़र में `contentful` लाइब्रेरी से एंट्री फ़ेच करता है, एट्रिब्यूट से पढ़ने के बजाय `entry.sys.id` को सीधे `urlId` को पास करें।

FastComments की अन्य फ्रंटएंड फ्रेमवर्क के लिए भी लाइब्रेरी हैं। उनमें से प्रत्येक एक `urlId` विकल्प स्वीकार करता है जो उसी तरह एंट्री ID लेता है:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)