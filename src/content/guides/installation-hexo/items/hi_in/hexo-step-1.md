Hexo आरंभीकरण के दौरान साइट के `scripts` फ़ोल्डर में मौजूद हर JavaScript फ़ाइल लोड करता है।

अपनी Hexo साइट के रूट फ़ोल्डर में (वह फ़ोल्डर जिसमें `_config.yml` है), एक फ़ोल्डर बनाएं जिसका नाम `scripts` हो, यदि वह पहले से मौजूद नहीं है। इसके अंदर, `fastcomments.js` नाम की एक फ़ाइल बनाएं:

[inline-code-attrs-start title = 'फ़ाइल का स्थान'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

साइट के `scripts` फ़ोल्डर का उपयोग करें, थीम के अंदर किसी फ़ोल्डर का नहीं, ताकि थीम को अपडेट या बदलने पर भी फ़ाइल सुरक्षित रहे।