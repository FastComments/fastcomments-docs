Wagtail हर पेज टाइप को उसके पेज मॉडल के नाम पर रखे गए टेम्पलेट के साथ रेंडर करता है। `blog` नामक ऐप में एक `BlogPage` मॉडल `blog/templates/blog/blog_page.html` का उपयोग करता है, जब तक कि मॉडल कोई अलग `template` सेट न करे।

उस पेज टाइप का टेम्पलेट खोलें जिसमें कमेंट्स होने चाहिए, और जहाँ कमेंट्स दिखने चाहिए वहाँ कमेंट्स टेम्पलेट को शामिल (include) करें:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

इस टेम्पलेट का बाकी हिस्सा एक उदाहरण है। अपना खुद का मार्कअप रखें और केवल `{% include %}` लाइन जोड़ें। यह लाइन एक `{% block %}` के अंदर होनी चाहिए, क्योंकि Django किसी अन्य टेम्पलेट को extend करने वाले टेम्पलेट में ब्लॉक के बाहर की सामग्री को आउटपुट नहीं करता।

इस चरण को हर उस पेज टाइप के लिए दोहराएँ जिसमें कमेंट्स होने चाहिए। प्रत्येक पेज के लिए टेम्पलेट को एक बार शामिल करें।

शामिल किया गया टेम्पलेट पेज टेम्पलेट से `page` और `request` वेरिएबल पढ़ता है। Wagtail हर पेज टेम्पलेट में `page` प्रदान करता है। `request` वेरिएबल के लिए `django.template.context_processors.request` कॉन्टेक्स्ट प्रोसेसर आवश्यक है, जो `wagtail start` से बनाए गए प्रोजेक्ट्स में सक्षम होता है।

टेम्पलेट में किए गए बदलावों को डिप्लॉय करें और एक प्रकाशित पेज खोलें। कमेंट विजेट वहीं दिखाई देगा जहाँ टेम्पलेट को शामिल किया गया था।