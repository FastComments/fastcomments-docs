Material for MkDocs में पेज कंटेंट के अंत में टेम्पलेट `partials/comments.html` शामिल है। थीम का अपना इस फ़ाइल का संस्करण खाली है।

निम्नलिखित कोड को `overrides/partials/comments.html` में कॉपी करें:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

यह टेम्पलेट एक हेडिंग आउटपुट करता है, जिसे थीम द्वारा साइट की भाषा में अनुवादित किया जाता है, और एक खाली कंटेनर। कंटेनर की `data-page` एट्रिब्यूट में वर्तमान पेज के लिए मान होते हैं:

- `urlId` पेज के कमेंट थ्रेड की पहचान करता है। यह साइट के भीतर पेज का पथ है, उदाहरण के लिए `/guide/install/`, या होमपेज के लिए `/`। एक पेज [पेजों को स्थानांतरित या नाम बदलना](#mkdocs-moving-pages) में वर्णित अनुसार `comments_id` के साथ एक अलग मान सेट कर सकता है।
- `url` पेज का पूरा URL है, जो `site_url` से जनरेट होता है।
- `pageTitle` मॉडरेशन टूल्स में पेज के लिए दिखाया जाने वाला शीर्षक है।

`tojson` फ़िल्टर मानों को एस्केप करता है, इसलिए शीर्षक में कोट्स मार्कअप को नहीं तोड़ते। `data-page` मान के चारों ओर सिंगल कोट्स रखें, क्योंकि JSON में डबल कोट्स होते हैं।

`page.url` में `site_url` में सेट किया गया पथ शामिल नहीं होता। यदि आप उसी FastComments अकाउंट के साथ दस्तावेज़ीकरण की कई प्रतियां प्रकाशित करते हैं, जैसे प्रति संस्करण एक फ़ोल्डर, तो समान पथ वाले पेज एक थ्रेड साझा करते हैं। उन्हें अलग करने के लिए, मान में एक प्रीफ़िक्स जोड़ें, उदाहरण के लिए `"/v2/" ~ page.url`।