जब कई सेक्शन एक ही लेआउट टेम्पलेट साझा करते हैं, तो विजेट को हर एंट्री टेम्पलेट में जोड़ने के बजाय लेआउट में एक बार जोड़ा जा सकता है। लेआउट उन टेम्पलेट्स के लिए भी रेंडर होता है जो किसी एंट्री से संबंधित नहीं होते, इसलिए कोड को `entry` वेरिएबल की जाँच में लपेटें:

[inline-code-attrs-start title = 'Craft CMS लेआउट स्निपेट'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft, किसी एंट्री के URL के लिए अनुरोध रेंडर करते समय `entry` वेरिएबल प्रदान करता है। इसमें सिंगल सेक्शन की एंट्रीज़ शामिल हैं, जैसे सिंगल के रूप में बनाया गया होमपेज, इसलिए वे पेज भी विजेट दिखाते हैं। टिप्पणियों को विशिष्ट सेक्शनों तक सीमित करने के लिए, विजेट को उन सेक्शनों के टेम्पलेट्स में जोड़ें, जैसा कि [Add the Widget to the Entry Template](#craft-cms-add-widget) में वर्णित है।

कोई टेम्पलेट जो `{% set %}` के साथ `entry` नाम का अपना वेरिएबल असाइन करता है, वह भी यह जाँच पास कर लेता है।

इस विधि या प्रति-सेक्शन विधि में से केवल एक का उपयोग करें, दोनों का नहीं, ताकि विजेट एक ही पेज पर दो बार आउटपुट न हो।