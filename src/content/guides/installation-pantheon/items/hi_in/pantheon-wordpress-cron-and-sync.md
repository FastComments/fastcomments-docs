प्लगइन FastComments से कमेंट्स को एक WP-Cron इवेंट, `fastcomments_cron_hook`, के साथ WordPress डेटाबेस में वापस कॉपी करता है। यह कॉपी बैकअप और उन प्लगइन्स के लिए रखी जाती है जो WordPress कमेंट्स पढ़ते हैं। कमेंट्स विज़िटर्स को FastComments से दिखाए जाते हैं, इसलिए सिंक शेड्यूल विज़िटर्स को दिखने वाली चीज़ों को प्रभावित नहीं करता।

#### सिंक अंतराल

प्लगइन के `Advanced Settings` पेज पर `Sync Interval` सेटिंग से चुनें कि सिंक कितनी बार चले:

- हर 24 घंटे (डिफ़ॉल्ट)
- हर घंटे
- हर 15 मिनट
- हर 5 मिनट

#### Pantheon WP-Cron कैसे चलाता है

Pantheon का WordPress upstream पेज रिक्वेस्ट्स पर WP-Cron को अक्षम कर देता है। इसके बजाय Pantheon Cron हर एनवायरनमेंट पर प्रति घंटा एक बार `wp cron event run --due-now` चलाता है। यह उन एनवायरनमेंट्स पर नहीं चलता जो निष्क्रिय हैं और स्पिन डाउन हो चुके हैं, और एक cron रन अधिकतम 180 सेकंड ले सकता है ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron))।

`Every 24 hours` और `Every hour` अंतराल Pantheon Cron के साथ शेड्यूल पर चलते हैं। `Every 15 minutes` और `Every 5 minutes` अंतराल प्रति घंटा अधिकतम एक बार चलते हैं, जब तक कोई बाहरी सेवा साइट के cron को कॉल न करे। Cron अधिक बार चलाने के लिए, Pantheon के दस्तावेज़ `wp-config-pantheon.php` के `require_once` से ऊपर `wp-config.php` में WP-Cron को अक्षम करने और बाहरी cron सेवा से, उदाहरण के लिए हर 15 मिनट, `https://example.com/wp-cron.php?doing_wp_cron` को कॉल करने का वर्णन करते हैं।

WordPress Multisite पर, Pantheon Cron डिफ़ॉल्ट रूप से अक्षम होता है और मानक WP-Cron पेज रिक्वेस्ट्स पर चलता है।

#### प्रारंभिक कमेंट अपलोड

सेटअप के दौरान, प्लगइन सेटअप पेज खुले रहने तक मौजूदा WordPress कमेंट्स को FastComments पर अपलोड करता है। यदि अपलोड पूरा होने से पहले सेटअप पेज बंद कर दिया जाता है, तो अपलोड वन-ऑफ WP-Cron इवेंट्स के माध्यम से जारी रहता है, जो Pantheon पर Pantheon Cron के साथ प्रति घंटा चलते हैं। अपलोड पूरा होने तक सेटअप पेज खुला रखें।

#### सिंक मैन्युअल रूप से चलाना

सिंक को किसी भी समय प्लगइन डैशबोर्ड से `Manually Sync` के साथ शुरू किया जा सकता है, जैसा कि [WordPress गाइड](/guide-installation-wordpress.html) में वर्णित है। Terminus के साथ, किसी एनवायरनमेंट के देय WP-Cron इवेंट्स चलाएँ:

[inline-code-attrs-start title = 'Terminus के साथ देय Cron इवेंट्स चलाएँ'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]