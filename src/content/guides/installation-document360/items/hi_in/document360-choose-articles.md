कस्टम JavaScript पूरे प्रोजेक्ट पर लागू होता है, जिसमें सभी वर्कस्पेस और भाषाएँ शामिल हैं। केवल कुछ आलेखों पर टिप्पणियाँ दिखाने के लिए, [चरण 2](#document360-add-javascript) से कोड में `shouldShowComments` फ़ंक्शन को बदलें। यह फ़ंक्शन आलेख का पथ प्राप्त करता है और टिप्पणियाँ दिखाने के लिए `true` या छिपाने के लिए `false` लौटाता है।

किसी आलेख का slug उसके URL का अंतिम खंड होता है। उदाहरण के लिए, `docs.example.com/docs/set-up-billing` का slug `set-up-billing` है।

#### आलेखों को बाहर रखें

[inline-code-attrs-start title = 'चयनित आलेखों पर टिप्पणियाँ छिपाएँ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### केवल चयनित आलेख शामिल करें

[inline-code-attrs-start title = 'केवल चयनित आलेखों पर टिप्पणियाँ दिखाएँ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### टिप्पणियों को एक वर्कस्पेस तक सीमित करें

एक से अधिक वर्कस्पेस वाले प्रोजेक्ट में, आलेख के URL में वर्कस्पेस का slug हो सकता है, जैसे `docs.example.com/v1/docs/set-up-billing`। `/v1/` को अपने वर्कस्पेस के पथ खंड से बदलें:

[inline-code-attrs-start title = 'एक वर्कस्पेस में टिप्पणियाँ दिखाएँ'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

`Connections` > `Integrations` में `Code inclusion/exclusion conditions` इंटीग्रेशन पर लागू होती हैं। ये `JavaScript` टैब में कोड पर लागू नहीं होती हैं।