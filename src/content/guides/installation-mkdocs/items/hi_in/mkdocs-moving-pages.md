किसी पेज का कमेंट थ्रेड उसके [urlId](/guide-customizations-and-configuration.html#url-id) द्वारा पहचाना जाता है, जिसे इस गाइड के टेम्पलेट्स पेज के पाथ से जनरेट करते हैं। पेज का टाइटल या साइट का डोमेन बदलने से उसका थ्रेड प्रभावित नहीं होता।

जब आप Markdown फ़ाइल का नाम बदलते हैं या उसे हिलाते (move) हैं, या `use_directory_urls` सेटिंग बदलते हैं, तो पाथ बदल जाता है। तब पेज एक नया, खाली थ्रेड लोड करता है। मौजूदा कमेंट्स पिछले पाथ के अंतर्गत सुरक्षित रहते हैं।

किसी पेज को हिलाते समय थ्रेड बनाए रखने के लिए, हिलाए गए पेज के front matter में `comments_id` को उसके पिछले पाथ पर सेट करें:

[inline-code-attrs-start title = 'हिलाए गए पेज का Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

मान को पिछले `urlId` से बिल्कुल मेल खाना चाहिए, जिसमें शुरुआत और अंत के स्लैश शामिल हैं। `docs/guide/install.md` से जनरेट हुए पेज के लिए, मान `/guide/install/` है। यदि `use_directory_urls` `false` है, तो मान `/guide/install.html` है।

`comments_id` इस गाइड के टेम्पलेट्स द्वारा परिभाषित एक प्रॉपर्टी है और यह MkDocs सेटिंग नहीं है। एक ही `comments_id` वाले दो पेज एक ही थ्रेड दिखाते हैं।