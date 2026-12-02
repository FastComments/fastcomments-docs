निम्नलिखित स्निपेट कॉपी करें। यदि `tenantId` `demo` है, तो अपने FastComments खाते में साइन इन करें और यह पेज पुनः लोड करें ताकि स्निपेट में आपकी टेनेंट ID शामिल हो।

[inline-code-attrs-start title = 'FastComments LearnWorlds कोर्स स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // हर Embed गतिविधि के लिए इस मान को बदलें। प्रत्येक मान एक अलग कमेंट थ्रेड है।
        var threadId = 'my-course-activity-1';

        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

पेस्ट करने से पहले, `threadId` मान बदलें। `threadId` मान विजेट को `urlId` के रूप में पास किया जाता है, जो कमेंट थ्रेड की पहचान करता है। हर Embed गतिविधि के लिए एक अलग मान उपयोग करें, जैसे `intro-course-lesson-1`। समान मान वाली दो गतिविधियाँ एक ही कमेंट दिखाती हैं। विवरण के लिए [URL ID](/guide-customizations-and-configuration.html#url-id) देखें।

स्निपेट को Embed लर्निंग गतिविधि के कोड फ़ील्ड में पेस्ट करें और `Save` पर क्लिक करें।

स्निपेट जहाँ संभव हो, पेज का पता और शीर्षक टॉप-लेवल ब्राउज़र विंडो से पढ़ता है, अन्यथा अपनी ही विंडो से। ये मान प्रत्येक कमेंट के साथ सहेजे जाते हैं और नोटिफिकेशन तथा मॉडरेशन डैशबोर्ड में लिंक के लिए उपयोग किए जाते हैं।