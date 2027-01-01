अपने प्रोजेक्ट के रूट फ़ोल्डर में (वह फ़ोल्डर जिसमें `pelicanconf.py` है), `theme_overrides` नाम का एक फ़ोल्डर बनाएँ। उसके अंदर, `article.html` नाम की एक फ़ाइल बनाएँ:

[inline-code-attrs-start title = 'फ़ाइल स्थान'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

फ़ोल्डर को `pelicanconf.py` में जोड़ें:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

यह मान एक सूची (list) होनी चाहिए। Pelican थीम के `templates` फ़ोल्डर को खोजने से पहले सूचीबद्ध फ़ोल्डरों में टेम्पलेट्स खोजता है।

सापेक्ष पथ (relative path) उस फ़ोल्डर से हल किया जाता है जिसमें `pelican` कमांड चलता है, इसलिए कमांड को प्रोजेक्ट के रूट फ़ोल्डर से चलाएँ।