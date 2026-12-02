`templateType: blog_post` एनोटेशन वाली एक कोडेड ब्लॉग पोस्ट टेम्पलेट फ़ाइल HubL के साथ विजेट को रेंडर कर सकती है। यह विधि `urlId` को पोस्ट ID पर सेट करती है, जो पोस्ट के URL स्लैग बदलने पर भी वही रहता है।

डिज़ाइन मैनेजर में टेम्पलेट बनाने और संपादित करने के लिए HubSpot में Design tools अनुमति आवश्यक है।

1. अपने HubSpot खाते में, `Content` > `Design Manager` पर जाएँ। यदि आपका खाता `More` मेनू दिखाता है, तो `More` > `Content` > `Design Manager` पर जाएँ।
2. फाइंडर में, अपने ब्लॉग द्वारा उपयोग किए गए ब्लॉग पोस्ट टेम्पलेट पर क्लिक करें। टेम्पलेट कोड एडिटर में दिखाया जाता है।
3. वह ब्लॉक खोजें जो HubSpot कमेंट्स मॉड्यूल को आउटपुट करता है। HubSpot के बॉयलरप्लेट थीम में यह इस तरह दिखता है:

[inline-code-attrs-start title = 'ब्लॉग पोस्ट टेम्पलेट में HubSpot कमेंट्स मॉड्यूल'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. उस ब्लॉक को नीचे दिए गए स्निपेट से बदलें। यदि टेम्पलेट में कोई कमेंट्स ब्लॉक नहीं है, तो `content.post_body` आउटपुट करने वाले एलिमेंट के बाद स्निपेट जोड़ें।

[inline-code-attrs-start title = 'HubSpot ब्लॉग पोस्ट टेम्पलेट स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. टेम्पलेट की जाँच करने के लिए `Preview` ड्रॉपडाउन का उपयोग करें, फिर `Publish changes` पर क्लिक करें।

`demo` को अपने टेनेंट ID से बदलें, जो [आपके FastComments खाते में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

स्निपेट इन HubL वेरिएबल्स का उपयोग करता है:

- `content.id`: ब्लॉग पोस्ट की अद्वितीय ID। इसे [urlId](/guide-customizations-and-configuration.html#url-id) के रूप में उपयोग किया जाता है, ताकि प्रत्येक पोस्ट की अपनी थ्रेड हो।
- `content.absolute_url`: पोस्ट का पूरा URL। FastComments इसका उपयोग नोटिफिकेशन ईमेल और मॉडरेशन पेज से पोस्ट को लिंक करने के लिए करता है।
- `content.name`: पोस्ट का शीर्षक, जो मॉडरेशन टूल्स में उपयोग के लिए थ्रेड के साथ संग्रहीत होता है।

`escape_js` फ़िल्टर मानों को एस्केप करता है ताकि शीर्षक या URL में मौजूद कोट्स JavaScript स्ट्रिंग को न तोड़ें।

यदि ब्लॉग पोस्ट टेम्पलेट किसी ऐसी थीम से संबंधित है जिसे सीधे संपादित नहीं किया जा सकता, जैसे HubSpot मार्केटप्लेस से इंस्टॉल की गई थीम, तो HubSpot के [child themes दस्तावेज़ीकरण](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) में बताया गया है कि चाइल्ड थीम कैसे बनाएँ और पैरेंट थीम के टेम्पलेट को कैसे ओवरराइड करें। एक खाते के पास कितनी चाइल्ड थीम हो सकती हैं, यह उसकी HubSpot सब्सक्रिप्शन पर निर्भर करता है।