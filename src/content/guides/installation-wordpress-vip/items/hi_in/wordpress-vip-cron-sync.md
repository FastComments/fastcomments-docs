प्लगइन WP-Cron इवेंट, `fastcomments_cron_hook` के माध्यम से FastComments से नई टिप्पणियों, संपादनों और हटाए गए आइटम को WordPress डेटाबेस में कॉपी करता है। यह कॉपी बैकअप और उन प्लगइन्स के लिए रखी जाती है जो WordPress टिप्पणियाँ पढ़ते हैं। टिप्पणियाँ विज़िटर्स को FastComments से दिखाई जाती हैं, इसलिए सिंक शेड्यूल विज़िटर्स को दिखने वाली चीज़ों को प्रभावित नहीं करता।

#### WordPress VIP क्रोन कैसे चलाता है

WordPress VIP WP-Cron इवेंट्स को Cron Control प्लगइन के साथ चलाता है। एक रनर हर 30 सेकंड में देय इवेंट्स की जाँच करता है और उन्हें वेब अनुरोधों को सेवा देने वाले कंटेनरों से अलग कंटेनरों में चलाता है। पेज व्यू क्रोन को ट्रिगर नहीं करते, और `wp-cron.php` अक्षम है ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/))।

FastComments सिंक मानक WP-Cron फ़ंक्शंस का उपयोग करता है और किसी Cron Control कॉन्फ़िगरेशन की आवश्यकता नहीं है। यह साइट ट्रैफ़िक या पेज कैशिंग के बावजूद शेड्यूल के अनुसार चलता है।

#### सिंक अंतराल

अंतराल FastComments प्लगइन पेज पर `Advanced Settings` के अंतर्गत `Sync Interval` से सेट किया जाता है:

- हर 24 घंटे (डिफ़ॉल्ट)
- हर घंटे
- हर 15 मिनट
- हर 5 मिनट

WordPress VIP के दस्तावेज़ीकरण में कहा गया है कि हर 15 मिनट से अधिक बार चलने वाले क्रोन इवेंट [साइट के प्रदर्शन को काफी प्रभावित कर सकते हैं](https://docs.wpvip.com/technical-references/code-review/vip-warnings/)। 15 मिनट या उससे अधिक का अंतराल उपयोग करें।

#### प्रारंभिक टिप्पणी अपलोड

यदि मौजूदा टिप्पणियों के अपलोड के दौरान सेटअप पेज बंद कर दिया जाता है, तो अपलोड `fastcomments_send_comments_continue_hook` हुक पर वन-ऑफ़ इवेंट्स के माध्यम से जारी रहता है। प्रत्येक इवेंट लगभग 15 सेकंड के लिए टिप्पणियाँ भेजता है और अगले को शेड्यूल करता है, जब तक सभी टिप्पणियाँ अपलोड नहीं हो जातीं।

#### सिंक इवेंट की जाँच

VIP-CLI के साथ, सिंक इवेंट और उसका अगला रन समय सूचीबद्ध करें, या इसे तुरंत चलाएँ:

[inline-code-attrs-start title = 'FastComments सिंक इवेंट की जाँच करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

मल्टीसाइट नेटवर्क पर, साइट चुनने के लिए `--url=<site-url>` जोड़ें।

सिंक को FastComments प्लगइन पेज से `Manually Sync` के साथ भी शुरू किया जा सकता है। उस वातावरण में जहाँ FastComments रुका हुआ है, इवेंट सिंक किए बिना समाप्त हो जाता है, जैसा कि [Environments and Data Sync](#wordpress-vip-environments) में वर्णित है।