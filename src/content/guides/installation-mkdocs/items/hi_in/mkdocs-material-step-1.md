अपने प्रोजेक्ट के रूट फ़ोल्डर में (वह फ़ोल्डर जिसमें `mkdocs.yml` है), निम्नलिखित फ़ोल्डर और खाली फ़ाइलें बनाएं:

[inline-code-attrs-start title = 'फ़ाइल स्थान'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

`mkdocs.yml` में निम्नलिखित सेटिंग्स जोड़ें:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

इन सेटिंग्स को फ़ाइल में पहले से मौजूद सेटिंग्स के साथ मर्ज करें। यदि `custom_dir` पहले से सेट है, तो `overrides` के स्थान पर मौजूदा फ़ोल्डर का उपयोग करें।

- `site_url` वह पता है जहाँ साइट प्रकाशित होती है। MkDocs इसका उपयोग प्रत्येक पेज का पूरा URL बनाने के लिए करता है, जिसका उपयोग FastComments नोटिफिकेशन ईमेल और मॉडरेशन पेज पर लिंक के लिए करता है। इंस्टेंट लोडिंग (`navigation.instant`) के लिए भी यह आवश्यक है।
- `custom_dir` वह फ़ोल्डर है जिसमें टेम्पलेट ओवरराइड होते हैं। इसमें मौजूद फ़ाइलें उसी पाथ की थीम फ़ाइलों को बदल देती हैं।
- `extra_javascript` के पाथ `docs` फ़ोल्डर के सापेक्ष होते हैं।