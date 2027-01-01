1. नॉलेज बेस पोर्टल में, `Settings` > `Knowledge base site` पर जाएँ।
2. बाईं नेविगेशन पैन में, `Site customization` खोलें और `Custom CSS & JavaScript` पर क्लिक करें।
3. `JavaScript` टैब चुनें।
4. निम्नलिखित कोड पेस्ट करें। यदि एडिटर में पहले से कोड मौजूद है, तो उसे मौजूदा कोड के बाद पेस्ट करें।

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // आपके नॉलेज बेस की डिफ़ॉल्ट भाषा का भाषा कोड।
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // किसी आर्टिकल पर कमेंट्स छिपाने के लिए false लौटाएँ।
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // केवल आर्टिकल पेजों में d360-article-content एलिमेंट होता है।
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. `demo` को अपने टेनेंट ID से बदलें, जो आपके [FastComments अकाउंट के कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।
6. यदि आपके नॉलेज बेस की डिफ़ॉल्ट भाषा अंग्रेज़ी नहीं है, तो `en` को उसके भाषा कोड से बदलें।
7. `Save` पर क्लिक करें।

`JavaScript` टैब केवल JavaScript लेता है। कोड के चारों ओर `<script>` टैग न जोड़ें।

यदि आपका FastComments अकाउंट EU क्षेत्र में है, तो स्क्रिप्ट को `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` से लोड करें और `window.FastCommentsUI` को पास की गई ऑब्जेक्ट में `region: 'eu'` जोड़ें।

कोड इस प्रकार व्यवहार करता है:

- FastComments स्क्रिप्ट एक बार लोड होती है। Document360 हर बार आर्टिकल सामग्री अपडेट होने पर `articleload` इवेंट फायर करता है, और `render` प्रत्येक इवेंट पर चलता है।
- जब रीडर कोई अन्य आर्टिकल खोलता है, तो पिछले विजेट को `destroy()` से हटा दिया जाता है और नए आर्टिकल के लिए एक नया विजेट बनाया जाता है।
- विजेट मुख्य सामग्री क्षेत्र के अंत में, आर्टिकल, फीडबैक प्रॉम्प्ट और संबंधित आर्टिकल्स के नीचे रखा जाता है।
- होम पेज में कोई आर्टिकल नहीं होता, इसलिए विजेट वहाँ नहीं दिखता।

एलिमेंट ID `main-content` और एलिमेंट नाम `d360-article-content` Document360 साइटों के मार्कअप से आते हैं और Document360 के दस्तावेज़ों में वर्णित नहीं हैं। यदि Document360 अपडेट के बाद विजेट दिखना बंद हो जाए, तो जाँचें कि दोनों अभी भी किसी आर्टिकल पेज पर मौजूद हैं।