निम्नलिखित कोड को `theme_overrides/article.html` में कॉपी करें:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` को अपने tenant ID से बदलें, जो [आपके FastComments खाते में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

यदि आपका खाता EU क्षेत्र में है, तो स्क्रिप्ट का पता `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` में बदलें और कॉन्फ़िगरेशन ऑब्जेक्ट में `region: 'eu'` जोड़ें।

टेम्पलेट इस प्रकार काम करता है:

- `{% extends "!theme/article.html" %}` सक्रिय थीम के article टेम्पलेट को extend करता है। `{{ super() }}` थीम का मूल article आउटपुट करता है, और विजेट उसके बाद रखा जाता है।
- `{% if %}` शर्ता ड्राफ्ट और उन लेखों को छोड़ देती है जिनमें [कमेंट बंद](#pelican-disable-per-article) किए गए हैं।
- `urlId` लेख की कमेंट थ्रेड की पहचान करता है। यह लेख के slug पर सेट होता है। [Slugs and Translations](#pelican-slugs-and-translations) देखें।
- `url` लेख का पूरा URL है, जिसका उपयोग FastComments नोटिफिकेशन ईमेल और मॉडरेशन पेज पर लिंक के लिए करता है। यह केवल तब शामिल होता है जब `SITEURL` एक पूरा पता हो।
- `tojson` फ़िल्टर प्रत्येक मान को उद्धृत और एस्केप की गई JavaScript स्ट्रिंग के रूप में आउटपुट करता है, इसलिए इसके चारों ओर उद्धरण चिह्न न जोड़ें।
- `body` क्लास विजेट को `notmyidea` थीम में कंटेंट कॉलम की चौड़ाई देती है।

#### अलग संरचना वाली थीम्स

कोड के लिए आवश्यक है कि थीम की `article.html` में `content` नाम का एक ब्लॉक परिभाषित हो, जैसा कि शामिल की गई `notmyidea` और `simple` थीम्स में होता है। यदि विजेट नहीं दिखता है, तो थीम की `article.html` खोलें और उस ब्लॉक का नाम उपयोग करें जिसमें लेख होता है।

यदि थीम की अपनी `article.html` नहीं है, तो Pelican `simple` थीम वाली का उपयोग करता है। उस स्थिति में, पहली पंक्ति को `{% extends "!simple/article.html" %}` में बदलें।