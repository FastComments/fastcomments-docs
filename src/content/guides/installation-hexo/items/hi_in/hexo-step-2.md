निम्नलिखित कोड को `scripts/fastcomments.js` में कॉपी करें:

[inline-code-attrs-start title = 'Hexo FastComments स्क्रिप्ट'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

यदि आप FastComments में लॉग इन हैं, तो ऊपर दिया गया स्निपेट आपकी टेनेंट ID रखता है। अन्यथा, `demo` को अपनी टेनेंट ID से बदलें।

यह स्क्रिप्ट निम्न प्रकार से काम करती है:

- `hexo.extend.injector.register` जेनरेट किए गए प्रत्येक पेज के समापन `</body>` टैग से पहले HTML डालता है।
- तीसरा आर्ग्युमेंट, `post`, इंजेक्शन को पोस्ट पेजों तक सीमित करता है, जो वे पेज हैं जहाँ Hexo का `is_post()` हेल्पर `true` होता है। होम, आर्काइव, कैटेगरी, टैग और स्टैंडअलोन पेजों को विजेट नहीं मिलता। जो पोस्ट अपने front-matter में कोई अन्य `layout` सेट करती है, वह `post` के बजाय उस लेआउट नाम से मैच होती है।
- विजेट कंटेनर पेज पर पहले `<article>` एलिमेंट के बाद रखा जाता है। यदि थीम `<article>` एलिमेंट का उपयोग नहीं करती, तो कंटेनर पेज बॉडी के अंत में जोड़ा जाता है।
- `urlId` पोस्ट के पाथ पर सेट होता है, उदाहरण के लिए `/2026/01/15/hello-world/`। किसी पोस्ट की कमेंट थ्रेड इस पाथ से पहचानी जाती है, इसलिए वही थ्रेड लोकल प्रीव्यू सर्वर और डिप्लॉय की गई साइट दोनों पर लोड होती है। यदि आप बाद में `_config.yml` में `permalink` या `root` सेटिंग बदलते हैं, तो पाथ बदल जाते हैं और मौजूदा थ्रेड अब उनकी पोस्ट से मैच नहीं होते।

इंजेक्ट किए गए मान Hexo के स्टार्ट होने पर एक बार जेनरेट होते हैं, इसलिए कोड `page.path` जैसे टेम्पलेट वेरिएबल का उपयोग करने के बजाय ब्राउज़र में `window.location.pathname` से पेज पाथ पढ़ता है।