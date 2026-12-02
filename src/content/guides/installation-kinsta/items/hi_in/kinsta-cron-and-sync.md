प्लगइन FastComments से कमेंट्स को एक WP-Cron इवेंट, `fastcomments_cron_hook`, के माध्यम से WordPress डेटाबेस में वापस कॉपी करता है। यह कॉपी बैकअप और उन प्लगइन्स के लिए रखी जाती है जो WordPress कमेंट्स पढ़ते हैं। कमेंट्स विज़िटर्स को FastComments से दिखाए जाते हैं, इसलिए सिंक शेड्यूल विज़िटर्स को दिखने वाली चीज़ों को प्रभावित नहीं करता।

#### सिंक अंतराल

प्लगइन के `Advanced Settings` पेज पर `Sync Interval` सेटिंग से चुनें कि सिंक कितनी बार चले:

- हर 24 घंटे में (डिफ़ॉल्ट)
- हर घंटे
- हर 15 मिनट में
- हर 5 मिनट में

#### Kinsta WP-Cron कैसे चलाता है

Kinsta हर साइट पर एक सर्वर क्रॉन जॉब चलाता है जो WP-Cron को हर 15 मिनट में चलाता है ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/))। WordPress उन पेज रिक्वेस्ट्स के दौरान भी WP-Cron चलाता है जो WordPress तक पहुँचती हैं, जब तक कि `wp-config.php` में `DISABLE_WP_CRON` को `true` पर सेट न किया गया हो। Kinsta के पेज कैश से सर्व किए गए पेज WordPress तक नहीं पहुँचते।

सर्वर क्रॉन के साथ, दैनिक, प्रति घंटा, और 15 मिनट के अंतराल बिना किसी अतिरिक्त कॉन्फ़िगरेशन के शेड्यूल पर चलते हैं। 5 मिनट का अंतराल उतनी ही बार चलता है जितनी बार WP-Cron चलता है। Kinsta सपोर्ट किसी साइट के लिए सर्वर क्रॉन अंतराल कम कर सकता है, और Kinsta सर्वर क्रॉन जॉब्स के लिए न्यूनतम अंतराल 5 मिनट है ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/))।

#### प्रारंभिक कमेंट अपलोड

सेटअप के दौरान, प्लगइन सेटअप पेज खुले रहने तक मौजूदा WordPress कमेंट्स को FastComments पर अपलोड करता है। यदि अपलोड पूरा होने से पहले सेटअप पेज बंद कर दिया जाता है, तो अपलोड वन-ऑफ WP-Cron इवेंट्स के माध्यम से जारी रहता है, इसलिए यह हर बार आगे बढ़ता है जब WP-Cron चलता है: Kinsta के सर्वर क्रॉन से हर 15 मिनट में, या WordPress तक पहुँचने वाली रिक्वेस्ट्स पर जल्दी। अपलोड पूरा होने तक सेटअप पेज खुला रखें।

#### सिंक को मैन्युअली चलाना

सिंक को किसी भी समय प्लगइन डैशबोर्ड से `Manually Sync` के साथ शुरू किया जा सकता है, जैसा कि [WordPress गाइड](/guide-installation-wordpress.html) में वर्णित है। SSH के माध्यम से, WP-CLI इवेंट को सीधे चला सकता है:

[inline-code-attrs-start title = 'WP-CLI के साथ FastComments सिंक चलाएँ'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]