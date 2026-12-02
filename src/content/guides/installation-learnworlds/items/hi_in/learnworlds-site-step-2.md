निम्नलिखित स्निपेट कॉपी करें। यदि `tenantId` `demo` है, तो अपने FastComments खाते में साइन इन करें और इस पेज को रीलोड करें ताकि स्निपेट में आपकी टेनेंट आईडी शामिल हो जाए।

[inline-code-attrs-start title = 'FastComments LearnWorlds पेज स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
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
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

फिर:

1. स्निपेट को साइडफॉर्म में `Embeddable script` बॉक्स में पेस्ट करें।
2. `Update` पर क्लिक करें।
3. पेज सेव करने के लिए `Save` पर क्लिक करें।

LearnWorlds एम्बेड केवल पेज अपडेट होने के बाद या प्रीव्यू करते समय रेंडर करता है, इसलिए तब तक एडिटर में कमेंट एरिया दिखाई नहीं दे सकता।

स्निपेट पेज पाथ को `urlId` के रूप में उपयोग करता है, इसलिए वही स्निपेट कई पेजों पर पेस्ट किया जा सकता है और हर पेज को अपनी अलग कमेंट थ्रेड मिलती है।