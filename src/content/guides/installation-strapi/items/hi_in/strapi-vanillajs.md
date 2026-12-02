Astro, Nuxt, या सर्वर-रेंडर किए गए टेम्पलेट्स जैसे React का उपयोग न करने वाले फ्रंटएंड FastComments स्क्रिप्ट के साथ विजेट लोड कर सकते हैं। एंट्री को रेंडर करने वाला टेम्पलेट एंट्री का `documentId` एक `data-entry-id` एट्रिब्यूट में लिखता है, और स्क्रिप्ट इसे `urlId` के रूप में विजेट को पास करती है:

[inline-code-attrs-start title = 'Strapi FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID शामिल करता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

`ENTRY_DOCUMENT_ID` को एंट्री के `documentId` के लिए टेम्पलेट एक्सप्रेशन से बदलें। उदाहरण के लिए, एक Astro कंपोनेंट में एट्रिब्यूट `data-entry-id={article.documentId}` के रूप में लिखा जाता है, और एक Vue टेम्पलेट में `:data-entry-id="article.documentId"` के रूप में।

यदि आपका FastComments खाता EU क्षेत्र में है, तो स्क्रिप्ट को `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` से लोड करें और `window.FastCommentsUI` को पास की गई ऑब्जेक्ट में `region: 'eu'` जोड़ें।

FastComments अन्य फ्रेमवर्क्स के लिए भी कंपोनेंट लाइब्रेरीज़ प्रदान करता है, जिनमें [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html), और [Svelte](/guide-lib-svelte.html) शामिल हैं। इन लाइब्रेरीज़ के साथ, `documentId` को कमेंट विजेट के `urlId` विकल्प के रूप में पास करें।