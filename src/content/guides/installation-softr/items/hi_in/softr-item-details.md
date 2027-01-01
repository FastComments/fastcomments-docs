ये चरण Softr Classic ऐप्स पर लागू होते हैं।

एक Item Details ब्लॉक हर रिकॉर्ड को उसी पेज पर दिखाता है। रिकॉर्ड का चयन URL द्वारा किया जाता है, उदाहरण के लिए `https://yourapp.softr.app/item-details?recordId=XXXXX`। उस पेज पर एक Custom Code ब्लॉक सभी रिकॉर्ड्स के लिए काम करता है, और कोड रिकॉर्ड ID का उपयोग करके कमेंट थ्रेड की पहचान करता है।

1. Softr Studio में उस पेज को खोलें जिसमें Item Details ब्लॉक है।
2. Item Details ब्लॉक के नीचे एक ब्लॉक जोड़ें, और `Static` चुनें, फिर `Custom code` चुनें।
3. ब्लॉक सेटिंग्स खोलें और निम्नलिखित कोड पेस्ट करें:

[inline-code-attrs-start title = 'FastComments Softr Item Details कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Softr SEO URLs /r/ के बाद रिकॉर्ड ID के साथ समाप्त होते हैं।
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // रिकॉर्ड के बिना दिखाने के लिए कोई थ्रेड नहीं है।
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

`demo` को अपने tenant ID से बदलें, जो [account code page](https://fastcomments.com/auth/my-account/get-acct-code) पर दिखाया गया है।

ऐप प्रकाशित करें, फिर अपनी सूची से दो रिकॉर्ड खोलें। प्रत्येक रिकॉर्ड का अपना कमेंट थ्रेड होता है।

#### रिकॉर्ड URLs

Softr एक रिकॉर्ड के लिए दो URL रूपों का दस्तावेज़ीकरण करता है: `recordId` क्वेरी पैरामीटर, और SEO रूप `https://yourdomain.com/page-name/SEO-slug/r/recordID`। कोड किसी भी रूप से रिकॉर्ड ID पढ़ता है।

यदि URL में कोई रिकॉर्ड ID नहीं है, तो कोड विजेट रेंडर नहीं करता है।

#### कई Item Details पेजों का उपयोग करना

थ्रेड की पहचान रिकॉर्ड ID द्वारा की जाती है, पेज द्वारा नहीं। यदि दो Item Details पेज एक ही रिकॉर्ड दिखाते हैं, तो दोनों एक ही कमेंट्स दिखाते हैं। थ्रेड्स को अलग रखने के लिए, किसी एक पेज पर `softr-record-` प्रीफिक्स बदलें। विवरण के लिए [URL ID](/guide-customizations-and-configuration.html#url-id) देखें।