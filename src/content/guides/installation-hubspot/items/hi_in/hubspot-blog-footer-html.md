ब्लॉग सेटिंग्स के `Templates` टैब में `Header HTML` और `Footer HTML` सेक्शन होते हैं। HubSpot Footer HTML को `standard_footer_includes` HubL वेरिएबल के माध्यम से आउटपुट करता है, जिसे पेज और ब्लॉग टेम्पलेट्स को `</body>` क्लोजिंग टैग से पहले रखना आवश्यक है। वहाँ जोड़ा गया कोड ब्लॉग पोस्ट टेम्पलेट को एडिट किए बिना हर पोस्ट पर चलता है।

1. अपने HubSpot अकाउंट में, ऊपरी नेविगेशन बार में सेटिंग्स आइकन पर क्लिक करें।
2. बाएँ साइडबार में, `Content` > `Blog` पर जाएँ।
3. यदि अकाउंट में एक से अधिक ब्लॉग हैं, तो `Current view` ड्रॉपडाउन मेनू से ब्लॉग चुनें।
4. `Templates` टैब पर क्लिक करें।
5. `Use custom header/footer HTML for blog posts` चुनें। इस विकल्प के बिना, Footer HTML ब्लॉग लिस्टिंग पेज पर भी लागू होगा, जिससे वहाँ भी अपनी एक कमेंट थ्रेड दिखाई देगी।
6. नीचे दिया गया स्निपेट ब्लॉग पोस्ट के footer HTML में पेस्ट करें।
7. नीचे बाईं ओर `Save` पर क्लिक करें।

[inline-code-attrs-start title = 'HubSpot ब्लॉग Footer HTML स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // विजेट इस सेलेक्टर से मैच करने वाले पहले एलिमेंट के बाद डाला जाता है।
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

`demo` को अपने टेनेंट ID से बदलें, जो आपके [FastComments अकाउंट के कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया जाता है।

यह स्क्रिप्ट विजेट को पेज पर पहले `<article>` एलिमेंट के बाद रखती है। यदि आपका ब्लॉग पोस्ट टेम्पलेट पोस्ट को `<article>` एलिमेंट में रैप नहीं करता है, तो `afterSelector` को उस एलिमेंट से मैच करने वाले CSS सेलेक्टर पर सेट करें जिसके बाद कमेंट्स आने चाहिए, जैसे पोस्ट बॉडी कंटेनर। यदि कोई एलिमेंट मैच नहीं करता है, तो विजेट `<main>` एलिमेंट के अंत में, या `<main>` एलिमेंट न होने पर पेज के अंत में जोड़ दिया जाता है।

यदि पेज पर `fastcomments-widget` ID वाला कोई एलिमेंट पहले से मौजूद है, तो स्क्रिप्ट विजेट को उसी एलिमेंट में रेंडर करती है।

`urlId` पेज पाथ पर सेट होता है, इसलिए हर पोस्ट की अपनी कमेंट थ्रेड होती है, और क्वेरी पैरामीटर या अलग डोमेन अलग थ्रेड नहीं बनाते। किसी पोस्ट का URL स्लैग बदलने से उसका पाथ बदल जाता है, जिससे उस पोस्ट के लिए एक नई, खाली थ्रेड शुरू हो जाती है। [कोडेड ब्लॉग पोस्ट टेम्पलेट](#hubspot-blog-post-template) विधि थ्रेड्स की पहचान पोस्ट ID से करती है।