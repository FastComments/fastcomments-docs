स्निपेट एडिटर खुल जाता है। कंटेंट एरिया के ऊपर, `Code View` चुनें, फिर निम्नलिखित कोड को कंटेंट एरिया में पेस्ट करें:

[inline-code-attrs-start title = 'DropInBlog FastComments स्मार्ट स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

जब आप FastComments में लॉग इन होते हैं, तो स्निपेट में `demo` के स्थान पर आपकी टेनेंट ID होती है। यदि यह अभी भी `tenantId: 'demo'` दिखाता है, तो लॉग इन करें और यह पेज पुनः लोड करें, या `demo` को अपनी टेनेंट ID से बदल दें।

दाईं ओर `Snippet Name` के अंतर्गत, `FastComments` जैसा एक नाम दर्ज करें। यह नाम केवल DropInBlog के अंदर दिखाया जाता है। `Active` चालू रहने दें।

<div class="screenshot white-bg">
    <div class="title">स्निपेट एडिटर में FastComments कोड</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="DropInBlog स्मार्ट स्निपेट एडिटर के Code View में पेस्ट किया गया FastComments कोड" />
</div>

स्निपेट सेव होने पर, एडिटर कोड को पुनः फॉर्मेट करता है और `<div>` के अंदर एक `<br>` जोड़ता है। इससे कमेंट सेक्शन पर कोई प्रभाव नहीं पड़ता।