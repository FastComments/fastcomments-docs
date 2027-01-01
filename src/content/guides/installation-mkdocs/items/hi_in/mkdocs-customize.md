विजेट के लिए स्टाइलिंग और कॉन्फ़िगरेशन विकल्प [कस्टमाइज़ेशन दस्तावेज़ीकरण](/guide-customizations-and-configuration.html) में वर्णित हैं।

Material for MkDocs के साथ, कॉन्फ़िगरेशन विकल्प `docs/javascripts/fastcomments.js` में `config` ऑब्जेक्ट में जोड़े जाते हैं। `mkdocs` और `readthedocs` थीम के साथ, इन्हें `overrides/main.html` में `window.FastCommentsUI` को पास की गई ऑब्जेक्ट में जोड़ा जाता है।

किसी भी फ़ाइल में बदलाव करने के बाद साइट को फिर से बिल्ड और डिप्लॉय करें।