`mkdocs` और `readthedocs` थीम्स में कमेंट्स के लिए कोई टेम्पलेट नहीं होता। विजेट को `main.html` में `content` ब्लॉक को एक्सटेंड करके जोड़ा जाता है।

अपने प्रोजेक्ट के रूट फ़ोल्डर में (वह फ़ोल्डर जिसमें `mkdocs.yml` है), `overrides` नाम का एक फ़ोल्डर बनाएं। इसे `mkdocs.yml` में थीम के `custom_dir` के रूप में सेट करें:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Read the Docs थीम के लिए, `name: readthedocs` का उपयोग करें। `site_url` को उस पते पर सेट करें जहाँ साइट प्रकाशित होती है, ताकि FastComments को प्रत्येक पेज का पूरा URL प्राप्त हो सके।

निम्नलिखित सामग्री के साथ `overrides/main.html` बनाएं:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

`demo` को अपने टेनेंट ID से बदलें, जो [आपके FastComments अकाउंट में कोड स्निपेट](https://fastcomments.com/auth/my-account/get-acct-code) में दिखाया गया है।

`{{ super() }}` थीम की मूल पेज सामग्री को आउटपुट करता है, और विजेट उसके बाद रखा जाता है। `col-md-9 offset-md-3` क्लासेस विजेट को `mkdocs` थीम के कंटेंट कॉलम के साथ संरेखित करते हैं। `readthedocs` थीम में इनका कोई प्रभाव नहीं होता।

यदि `overrides/main.html` पहले से मौजूद है, तो मौजूदा फ़ाइल में `content` ब्लॉक जोड़ें।

#### पेज चुनें

विजेट उन पेजों पर दिखाई देता है जो अपने फ्रंट मैटर में `comments: true` सेट करते हैं:

[inline-code-attrs-start title = 'पेज फ्रंट मैटर'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

`comments: false` सेट करने वाले पेजों को छोड़कर हर पेज पर कमेंट्स दिखाने के लिए, `main.html` में कंडीशन बदलें:

[inline-code-attrs-start title = 'सभी पेजों के लिए कंडीशन'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### डार्क मोड

पेज लोड होने पर विजेट डार्क पेज बैकग्राउंड का पता लगाता है। यदि `mkdocs` थीम में `user_color_mode_toggle` सक्षम है और कोई विज़िटर कलर मोड बदलता है, तो विजेट अगले पेज लोड पर बदल जाता है। इसे तुरंत बदलने के लिए, [डार्क मोड टॉगल करना](/guide-customizations-and-configuration.html#has-dark-background-toggle) में वर्णित अनुसार विजेट के `update` फ़ंक्शन को कॉल करें।