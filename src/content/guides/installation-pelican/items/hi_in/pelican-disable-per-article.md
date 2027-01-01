Pelican कस्टम मेटाडेटा को टेम्पलेट्स के लिए उपलब्ध कराता है। इस गाइड का टेम्पलेट `comments` नामक मेटाडेटा फ़ील्ड पढ़ता है और जब उसका मान `false` होता है तो विजेट को छोड़ देता है।

Markdown आलेख में, फ़ाइल के शीर्ष पर मेटाडेटा में यह फ़ील्ड जोड़ें:

[inline-code-attrs-start title = 'Markdown आलेख'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

reStructuredText आलेख में, फ़ील्ड लिस्ट सिंटैक्स का उपयोग करें:

[inline-code-attrs-start title = 'reStructuredText आलेख'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

कमेंट बंद करने से आलेख से विजेट हट जाता है। मौजूदा कमेंट डिलीट नहीं होते, और यदि फ़ील्ड हटा दिया जाए तो वे फिर से दिखाई देते हैं।

कमेंट डिफ़ॉल्ट रूप से बंद रखने के लिए, `pelicanconf.py` में `DEFAULT_METADATA` में यह फ़ील्ड सेट करें, और जिन आलेखों में कमेंट चाहिए उनमें से प्रत्येक में `Comments: true` जोड़ें:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]