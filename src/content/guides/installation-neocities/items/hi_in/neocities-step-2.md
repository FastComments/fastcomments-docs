कमेंट सेक्शन जहाँ होना चाहिए, उस स्थिति पर निम्नलिखित कोड फ़ाइल में पेस्ट करें, उदाहरण के लिए सीधे `</body>` टैग से पहले:

[inline-code-attrs-start title = 'Neocities FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

जब आप FastComments में लॉग इन होते हैं, तो स्निपेट में `demo` के स्थान पर आपकी tenant ID होती है। यदि यह अभी भी `tenantId: 'demo'` दिखाता है, तो लॉग इन करें और इस पेज को रीलोड करें, या `demo` को अपनी tenant ID से बदल दें।

`<div>` वह कंटेनर है जिसमें विजेट रेंडर होता है। कमेंट सेक्शन को पेज पर कहीं और रखने के लिए, `<div>` को हटा दें और दोनों `<script>` टैग को उसके बाद रखें।