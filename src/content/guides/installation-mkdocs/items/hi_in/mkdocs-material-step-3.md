निम्नलिखित कोड को `docs/javascripts/fastcomments.js` में कॉपी करें:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

`demo` को अपने tenant ID से बदलें, जो [आपके FastComments अकाउंट में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

यदि आपका अकाउंट EU क्षेत्र में है, तो स्क्रिप्ट का पता `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` में बदलें और `config` ऑब्जेक्ट में `region: 'eu'` जोड़ें।

#### तुरंत लोडिंग (Instant Loading)

जब `navigation.instant` सुविधा सक्षम होती है, तो Material for MkDocs पेज को रीलोड किए बिना पेज की सामग्री को बदल देता है और बदली गई सामग्री के अंदर की स्क्रिप्ट को फिर से चलाता है। FastComments कोड एक अलग फ़ाइल में है, बदली गई सामग्री के बाहर, ताकि instant navigation इसे दोबारा न चलाए।

Material for MkDocs `document$` observable प्रदान करता है, जो पहले पेज लोड के बाद और प्रत्येक instant navigation के बाद उत्सर्जित (emit) होता है। प्रत्येक इवेंट पर, कोड पिछले पेज का विजेट हटा देता है और नए पेज के लिए एक बनाता है। `embed-v2.min.js` एक बार लोड होता है, पहले उस पेज पर जिसमें कमेंट सक्षम हैं। यदि `document$` उपलब्ध नहीं है, तो कोड पेज लोड होने पर चलता है।

#### डार्क मोड

Material for MkDocs सक्रिय रंग योजना को `<body>` एलिमेंट के `data-md-color-scheme` एट्रिब्यूट में संग्रहीत करता है। कोड इस एट्रिब्यूट से `hasDarkBackground` सेट करता है और जब कोई विज़िटर पैलेट टॉगल का उपयोग करता है तो विजेट को अपडेट करता है।

`slate` थीम की डार्क रंग योजना है। यदि आपकी साइट कस्टम डार्क स्कीम का उपयोग करती है, तो `isDark` फ़ंक्शन में `slate` को उस स्कीम के नाम से बदलें।