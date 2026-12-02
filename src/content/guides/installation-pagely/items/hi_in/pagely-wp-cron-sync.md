प्लगइन WP-Cron इवेंट, `fastcomments_cron_hook`, के माध्यम से FastComments से नई टिप्पणियाँ, संपादन और हटाए गए आइटम WordPress डेटाबेस में कॉपी करता है। अंतराल FastComments प्लगइन पेज पर `Advanced Settings` के अंतर्गत `Sync Interval` से सेट किया जाता है: हर 24 घंटे (डिफ़ॉल्ट), हर घंटे, हर 15 मिनट, या हर 5 मिनट। एक बड़ा प्रारंभिक टिप्पणी इंपोर्ट भी वन-ऑफ WP-Cron इवेंट्स के माध्यम से बैकग्राउंड में जारी रहता है।

#### Pagely WP-Cron कैसे चलाता है

Pagely पर, WP-Cron पेज लोड पर नहीं चलता। VPS प्लान पर डिफ़ॉल्ट रूप से एक सर्वर-स्तरीय cron हर तीन मिनट में WordPress के शेड्यूल किए गए कार्यों को चलाता है, और अंतराल को समायोजित किया जा सकता है ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms))। FastComments सिंक शेड्यूल के अनुसार चलता है चाहे पेज कैश से सर्व किए गए हों या नहीं, निर्धारित समय के लगभग तीन मिनट बाद तक। किसी कॉन्फ़िगरेशन परिवर्तन की आवश्यकता नहीं है।

WordPress डैशबोर्ड एक नोटिस दिखा सकता है कि `DISABLE_WP_CRON` true पर सेट है और शेड्यूल किए गए कार्य नहीं चल रहे हैं। Pagely इस नोटिस को अपेक्षित व्यवहार के रूप में प्रलेखित करता है: शेड्यूल किए गए कार्य इसके बजाय सर्वर cron द्वारा चलाए जाते हैं ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings))।

#### सिंक इवेंट की जाँच करना

SSH के माध्यम से, WP-CLI के साथ सिंक इवेंट और उसका अगला रन समय सूचीबद्ध करें, या इसे तुरंत चलाएँ:

[inline-code-attrs-start title = 'FastComments सिंक इवेंट की जाँच करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

सिंक को FastComments प्लगइन पेज से `Manually Sync` के साथ भी शुरू किया जा सकता है।