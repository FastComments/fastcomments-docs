चरण 2 का टेम्पलेट उन पृष्ठों पर विजेट दिखाता है जहाँ `comments` प्रॉपर्टी `true` है।

#### एक पृष्ठ

पृष्ठ की Markdown फ़ाइल के शीर्ष पर फ्रंट मैटर में `comments: true` जोड़ें:

[inline-code-attrs-start title = 'पेज फ्रंट मैटर'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### एक फ़ोल्डर के सभी पृष्ठ

meta प्लगइन किसी फ़ोल्डर और उसके उपफ़ोल्डरों के हर पृष्ठ पर फ्रंट मैटर लागू करता है। यह Material for MkDocs 9.6.0 और बाद के संस्करणों में शामिल है। इसे `mkdocs.yml` में सक्षम करें:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs `search` प्लगइन को डिफ़ॉल्ट रूप से केवल तब सक्षम करता है जब `plugins` सेटिंग मौजूद न हो, इसलिए सर्च बार बनाए रखने के लिए `search` को स्पष्ट रूप से सूचीबद्ध करें।

फ़ोल्डर में `.meta.yml` नाम की एक फ़ाइल बनाएं, उदाहरण के लिए `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

फ़ोल्डर में किसी एक पृष्ठ के लिए कमेंट बंद करने के लिए, उस पृष्ठ के फ्रंट मैटर में `comments: false` सेट करें।

#### सभी पृष्ठ

meta प्लगइन के बिना हर पृष्ठ पर कमेंट दिखाने के लिए, `overrides/partials/comments.html` की पहली पंक्ति को निम्नलिखित से बदलें:

[inline-code-attrs-start title = 'सभी पेजों के लिए शर्त'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

जो पृष्ठ अपने फ्रंट मैटर में `comments: false` सेट करते हैं, वे विजेट नहीं दिखाते। blog प्लगइन द्वारा जनरेट किए गए पोस्ट लिस्टिंग पृष्ठ ऐसे टेम्पलेट का उपयोग करते हैं जिसमें comments partial शामिल नहीं होता, इसलिए विजेट ब्लॉग पोस्ट पर दिखता है, लिस्टिंग पर नहीं।

#### साइट का पूर्वावलोकन करें

`mkdocs serve` के साथ लोकल सर्वर शुरू करें और ऐसा पृष्ठ खोलें जिस पर कमेंट सक्षम हैं। विजेट पृष्ठ सामग्री के नीचे दिखाई देता है।

लोकल पूर्वावलोकन और प्रकाशित साइट किसी पृष्ठ के लिए समान `urlId` का उपयोग करते हैं, इसलिए पूर्वावलोकन में पोस्ट किए गए कमेंट प्रकाशित पृष्ठ की थ्रेड में जुड़ जाते हैं।