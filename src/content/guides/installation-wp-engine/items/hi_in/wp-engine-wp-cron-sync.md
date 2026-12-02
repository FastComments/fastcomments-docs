प्लगइन FastComments से नई टिप्पणियाँ, संपादन और डिलीट को WP-Cron इवेंट `fastcomments_cron_hook` के माध्यम से WordPress डेटाबेस में कॉपी करता है। अंतराल FastComments प्लगइन पेज पर `Advanced Settings` के अंतर्गत `Sync Interval` से सेट किया जाता है: हर 24 घंटे (डिफ़ॉल्ट), हर घंटे, हर 15 मिनट, या हर 5 मिनट। एक बड़ा प्रारंभिक टिप्पणी इंपोर्ट भी one-off WP-Cron इवेंट्स के माध्यम से बैकग्राउंड में जारी रहता है।

#### डिफ़ॉल्ट WP-Cron व्यवहार

डिफ़ॉल्ट रूप से, WP-Cron पेज लोड होने पर देय इवेंट्स की जाँच करता है, इसलिए इवेंट्स केवल तब चलते हैं जब साइट को ट्रैफ़िक मिलता है। WP Engine कम ट्रैफ़िक को इवेंट के निर्धारित समय पर न चलने का सबसे आम कारण बताता है ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/))। पेज कैश से सर्व किए गए पेज व्यू PHP द्वारा प्रोसेस नहीं किए जाते और WP-Cron को ट्रिगर नहीं करते, इसलिए ऐसी साइट पर जहाँ अधिकांश अनाम ट्रैफ़िक कैश किया जाता है, FastComments सिंक चयनित अंतराल से देर से चल सकता है।

#### Alternate Cron सक्षम करना

WP Engine का Alternate Cron सर्वर पर एक सेवा है जो हर मिनट `wp-cron.php` को रिक्वेस्ट करती है और देय इवेंट्स चलाती है। प्रत्येक उस एनवायरनमेंट के लिए इसे सक्षम करें जहाँ प्लगइन सक्रिय है:

1. WP Engine User Portal में, `Sites` पेज पर जाएँ और एनवायरनमेंट चुनें।
2. बाएँ मेनू में `Utilities` पर क्लिक करें। आपको `Advanced` ड्रॉपडाउन का विस्तार करना पड़ सकता है।
3. `Alternate cron` टॉगल चालू करें।

Alternate Cron एनवायरनमेंट की `wp-config.php` में `define( 'DISABLE_WP_CRON', true );` सेट करता है। वह लाइन मैन्युअल रूप से जोड़ने से Alternate Cron सक्षम नहीं होता।

Alternate Cron WP Engine के पासवर्ड प्रोटेक्शन के साथ काम करता है। यह अन्य तरीकों से सुरक्षित एनवायरनमेंट पर काम नहीं करता, जैसे बेसिक ऑथेंटिकेशन, क्योंकि `wp-cron.php` सार्वजनिक रूप से सुलभ रहना चाहिए। WP-Cron बेसिक ऑथेंटिकेशन के पीछे वाली साइटों पर भी काम नहीं करता।

#### सिंक इवेंट की जाँच

SSH के माध्यम से, WP-CLI के साथ सिंक इवेंट और उसका अगला रन समय सूचीबद्ध करें, या इसे तुरंत चलाएँ:

[inline-code-attrs-start title = 'FastComments सिंक इवेंट की जाँच करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

सिंक को FastComments प्लगइन पेज से `Manually Sync` के साथ भी शुरू किया जा सकता है।