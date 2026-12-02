थीम कोड में, `<data:post.body/>` टैग खोजें। Blogger इस टैग को हर पोस्ट की सामग्री से बदल देता है। निम्नलिखित कोड सीधे इसके बाद पेस्ट करें:

[inline-code-attrs-start title = 'Blogger FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<b:if cond='data:blog.pageType == "item"'>
  <div id='fastcomments-widget' expr:data-url-id='data:post.id' expr:data-url='data:post.url' expr:data-title='data:post.title'></div>
  <script src='https://cdn.fastcomments.com/js/embed-v2.min.js'></script>
  <script>
  //<![CDATA[
  (function () {
      var container = document.getElementById('fastcomments-widget');
      window.FastCommentsUI(container, {
          tenantId: 'demo',
          urlId: container.getAttribute('data-url-id'),
          url: container.getAttribute('data-url'),
          pageTitle: container.getAttribute('data-title')
      });
  })();
  //]]>
  </script>
</b:if>
[inline-code-end]

जब आप FastComments में लॉग इन होते हैं, तो स्निपेट में `demo` के स्थान पर आपकी टेनेंट ID होती है। यदि यह अभी भी `tenantId: 'demo'` दिखाता है, तो लॉग इन करें और इस पेज को रीलोड करें, या `demo` को अपनी टेनेंट ID से बदल दें।

थीम सहेजने के लिए `Save` पर क्लिक करें।

कोड इस प्रकार काम करता है:

- `<b:if cond='data:blog.pageType == "item"'>` विजेट को केवल सिंगल पोस्ट पेजों तक सीमित करता है। Blogger पोस्ट पेजों के लिए पेज टाइप `item`, होम पेज के लिए `index`, और आर्काइव पेजों के लिए `archive` रिपोर्ट करता है, इसलिए विजेट उन पेजों पर रेंडर नहीं होता जो कई पोस्ट सूचीबद्ध करते हैं।
- `expr:` एट्रिब्यूट्स पोस्ट ID, पर्मालिंक, और शीर्षक को कंटेनर एलिमेंट में लिखते हैं। `data:post.id` संख्यात्मक पोस्ट ID है और इसे `urlId` के रूप में उपयोग किया जाता है, ताकि यदि पोस्ट का पर्मालिंक बदले तो भी कमेंट थ्रेड पोस्ट से जुड़ा रहे। `data:post.url` को नोटिफिकेशन और मॉडरेशन टूल्स में पोस्ट का लिंक संग्रहीत किया जाता है।
- Blogger थीम XML दस्तावेज़ होते हैं। `//<![CDATA[` और `//]]>` लाइनें स्क्रिप्ट को कैरेक्टर डेटा के रूप में चिह्नित करती हैं ताकि थीम पार्सर इसे मार्कअप की तरह पढ़ने की कोशिश न करे।

यदि थीम में `<data:post.body/>` एक से अधिक बार है, तो कोड केवल उनमें से एक के बाद जोड़ें। विजेट पेज पर `fastcomments-widget` id वाले पहले एलिमेंट में रेंडर होता है।

कमेंट विजेट पोस्ट सामग्री के नीचे दिखाई देता है, यह पुष्टि करने के लिए कोई भी प्रकाशित पोस्ट खोलें।