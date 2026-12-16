वही कोड बिना किसी बदलाव के हर उस पेज पर पेस्ट किया जा सकता है जिस पर कमेंट्स चाहिए। हर पेज को अपना अलग कमेंट थ्रेड मिलता है, जो पेज के पते (address) से पहचाना जाता है।

Neocities HTML फ़ाइल को उसके `.html` एक्सटेंशन के बिना सर्व करता है और `/about.html` को `/about` पर रीडायरेक्ट करता है। इसलिए एक पेज का एक ही पता और एक ही थ्रेड होता है।

Neocities में पेज टेम्पलेट्स नहीं होते, इसलिए कोड हर HTML फ़ाइल में अलग-अलग जोड़ा जाता है। स्टैटिक साइट जेनरेटर से बनाकर Neocities पर अपलोड की गई साइट कोड को जेनरेटर की लेआउट फ़ाइल में एक बार रख सकती है।

## फ़ाइल का नाम बदलने पर भी थ्रेड बनाए रखना

किसी फ़ाइल का नाम बदलने या उसे हटाकर कहीं और रखने से पेज का पता बदल जाता है। तब पेज पर एक नया, खाली थ्रेड दिखता है, और मौजूदा कमेंट्स पुराने पते से जुड़े रह जाते हैं।

कमेंट्स को फ़ाइल के नाम की परवाह किए बिना पेज से जोड़े रखने के लिए, एक निश्चित `urlId` सेट करें:

[inline-code-attrs-start title = 'निश्चित urlId के साथ Neocities FastComments कोड'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

हर पेज पर अलग `urlId` इस्तेमाल करें। जो पेज एक ही `urlId` इस्तेमाल करते हैं, वे एक ही थ्रेड दिखाते हैं। विवरण के लिए [कमेंट्स पेजों और आर्टिकल्स से कैसे जुड़े होते हैं](/guide-customizations-and-configuration.html#url-id) देखें।