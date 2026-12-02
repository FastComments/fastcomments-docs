निम्नलिखित कोड को `Custom Code` पॉपअप में कॉपी करें:

[inline-code-attrs-start title = 'FastComments Teachable लेसन स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // हर लेसन में एक अलग मान का उपयोग करें।
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // क्रॉस-ओरिजिन फ्रेम पैरेंट पेज को नहीं पढ़ सकता; फ्रेम के मान रखें।
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

यदि स्निपेट में `tenantId: 'demo'` है, तो आप FastComments में साइन इन नहीं हैं। साइन इन करें और स्निपेट को फिर से कॉपी करें, या `demo` को अपने टेनेंट ID से बदलें।

### लेसन ID सेट करना

`my-course-lesson-1` को ऐसे मान में बदलें जो लेसन के लिए अद्वितीय हो, जैसे कोर्स का नाम उसके बाद लेसन नंबर। जो लेसन एक ही मान का उपयोग करते हैं, वे एक ही कमेंट थ्रेड दिखाते हैं।

स्निपेट `urlId` को पेज के पते से प्राप्त करने के बजाय स्पष्ट रूप से सेट करता है। इससे हर लेसन का कमेंट थ्रेड अलग रहता है, चाहे Teachable Custom Code ब्लॉक को सीधे लेसन पेज में रेंडर करे या किसी फ्रेम के अंदर। `url` और `pageTitle` मान, जिनका उपयोग नोटिफिकेशन ईमेल और मॉडरेशन टूल्स में कमेंट्स को लेसन से जोड़ने के लिए किया जाता है, ब्राउज़र द्वारा अनुमति देने पर लेसन पेज से पढ़े जाते हैं।

कोड पेस्ट करने के बाद, `Save` पर क्लिक करें।