#### अपडेट करना

प्लगइन को रिपॉज़िटरी में उसकी डायरेक्टरी को बदलकर अपडेट किया जाता है। एक नई ब्रांच में:

[inline-code-attrs-start title = 'FastComments प्लगइन अपडेट करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

ब्रांच को पुश करें और पहली इंस्टॉलेशन की तरह पुल रिक्वेस्ट खोलें। प्लगइन डिप्लॉयमेंट के बाद पहले WordPress रिक्वेस्ट पर नए वर्ज़न का पता लगाता है और आवश्यकता होने पर अपनी डेटाबेस टेबल्स को अपडेट करता है। FastComments से कनेक्शन और प्लगइन सेटिंग्स बनी रहती हैं।

VIP Dashboard का `Plugins` पैनल डिप्लॉय किए गए प्लगइन्स के लिए उपलब्ध अपडेट दिखाता है ([Codebase Manager](https://docs.wpvip.com/codebase-manager/))।

#### हटाना

प्लगइन को डिएक्टिवेट करने से WordPress डेटाबेस से कनेक्शन टोकन हट जाता है और सिंक इवेंट अनशेड्यूल हो जाता है। यह कोड केवल तब चलता है जब प्लगइन `Plugins` स्क्रीन पर डिएक्टिवेट किया जाता है। `plugin-loader.php` से लाइन हटाने पर यह नहीं चलता, और टोकन तथा शेड्यूल किया गया इवेंट डेटाबेस में बने रहते हैं।

कोड में एक्टिवेट किए गए प्लगइन को हटाने के लिए:

1. `/client-mu-plugins/plugin-loader.php` से `wpcom_vip_load_plugin()` लाइन हटाएँ और डिप्लॉय करें। `plugins/fastcomments` डायरेक्टरी बनाए रखें।
2. `Plugins` स्क्रीन पर, यदि प्लगइन इनएक्टिव है तो FastComments के नीचे `Activate` पर क्लिक करें, और फिर `Deactivate` पर क्लिक करें।
3. रिपॉज़िटरी से `plugins/fastcomments` डायरेक्टरी हटाएँ और डिप्लॉय करें।

WordPress में सिंक की गई टिप्पणियाँ WordPress डेटाबेस में बनी रहती हैं, और थीम का कमेंट सेक्शन फिर से दिखाई देता है। आपके FastComments अकाउंट की टिप्पणियाँ डिलीट नहीं होतीं। पहले हाल की टिप्पणियाँ WordPress में कॉपी करने के लिए, प्लगइन हटाने से पहले `Manually Sync` चलाएँ।