थीम HTML में, `{/block:Posts}` क्लोज़िंग टैग खोजें। Tumblr, `{block:Posts}` और `{/block:Posts}` के बीच की सब कुछ हर पोस्ट के लिए एक बार रेंडर करता है। निम्नलिखित कोड को सीधे `{/block:Posts}` से पहले पेस्ट करें:

[inline-code-attrs-start title = 'Tumblr FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

जब आप FastComments में लॉग इन होते हैं, तो स्निपेट में `demo` के स्थान पर आपकी टेनेंट ID होती है। यदि यह अभी भी `tenantId: 'demo'` दिखाता है, तो लॉग इन करें और यह पेज रीलोड करें, या `demo` को अपनी टेनेंट ID से बदल दें।

परिणाम जांचने के लिए, `Update Preview` पर क्लिक करें। पूरा होने पर, बैक ऐरो पर क्लिक करें, फिर `Save` पर क्लिक करें।

कोड इस प्रकार काम करता है:

- `{block:PermalinkPage}` अपनी सामग्री केवल पोस्ट परमालिंक पेजों पर रेंडर करता है, इसलिए विजेट उन पेजों पर नहीं जुड़ता जो कई पोस्ट दिखाते हैं।
- `{PostID}` पोस्ट की संख्यात्मक ID है और इसे `urlId` के रूप में उपयोग किया जाता है। यदि पोस्ट का परमालिंक बदल जाता है तो भी कमेंट थ्रेड पोस्ट से जुड़ा रहता है।
- `{JSPermalink}` पोस्ट का परमालिंक JavaScript स्ट्रिंग के रूप में, कोट्स सहित, आउटपुट करता है। इसे नोटिफिकेशन और मॉडरेशन टूल्स में पोस्ट के लिंक के रूप में संग्रहीत किया जाता है।

विजेट को परमालिंक पेज पर कहीं और रखने के लिए, कोड को `{block:Posts}` ब्लॉक के भीतर किसी अन्य स्थान पर ले जाएँ।