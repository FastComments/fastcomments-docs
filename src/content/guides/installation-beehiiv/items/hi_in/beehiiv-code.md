दोनों बिल्डरों में एक ही कोड उपयोग किया जाता है, और हर उस पेज पर भी जहाँ कमेंट्स होने चाहिए:

[inline-code-attrs-start title = 'FastComments beehiiv कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

`demo` को अपने tenant ID से बदलें, जो [account code page](https://fastcomments.com/auth/my-account/get-acct-code) पर दिखाया जाता है।

#### कमेंट थ्रेड्स

कोड पेज पाथ का उपयोग करता है, उदाहरण के लिए `/community`, जो कमेंट थ्रेड की पहचान करने वाले `urlId` के रूप में। क्वेरी पैरामीटर पाथ का हिस्सा नहीं होते। जो पाठक ईमेल से `utm_source` जैसे पैरामीटर वाला लिंक खोलता है, वह वही थ्रेड देखता है जो सीधे पेज खोलने वाला पाठक देखता है।

यदि किसी पेज का स्लग बदलता है, तो उसका पाथ बदल जाता है और एक नया थ्रेड उपयोग होता है।

यदि एक FastComments अकाउंट का उपयोग कई beehiiv वेबसाइटों के लिए किया जाता है, तो हर वेबसाइट के लिए अलग प्रीफिक्स जोड़ें, उदाहरण के लिए `urlId: 'my-newsletter' + path`। अन्यथा दोनों वेबसाइटों पर एक ही पाथ वाले पेज एक ही थ्रेड साझा करेंगे। विवरण के लिए [URL ID](/guide-customizations-and-configuration.html#url-id) देखें।

#### पेज लोड के बिना नेविगेशन

beehiiv के दस्तावेज़ों में यह नहीं बताया गया है कि प्रकाशित वेबसाइट हर पेज के लिए नया डॉक्यूमेंट लोड करती है या विज़िटर के पेजों के बीच जाने पर स्क्रिप्ट फिर से चलती हैं। कोड हर सेकंड में दो बार पेज पाथ की जाँच करता है। जब पाथ बदलता है, तो यह विजेट को हटाकर नए पाथ के लिए थ्रेड लोड करता है।