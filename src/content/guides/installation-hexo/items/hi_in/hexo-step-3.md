स्क्रिप्ट Hexo शुरू होने पर लोड होती हैं। यदि `hexo server` पहले से चल रहा है, तो उसे रोकें और दोबारा शुरू करें ताकि वह `scripts/fastcomments.js` लोड कर सके:

[inline-code-attrs-start title = 'लोकल सर्वर शुरू करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

`http://localhost:4000/` पर एक पोस्ट खोलें और जांचें कि कमेंट विजेट पोस्ट कंटेंट के नीचे दिखाई दे रहा है।

जब विजेट अपेक्षा के अनुसार दिखाई दे, तो अपने सामान्य वर्कफ़्लो से साइट जनरेट और डिप्लॉय करें, उदाहरण के लिए:

[inline-code-attrs-start title = 'जनरेट और डिप्लॉय करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` कैश फ़ाइल और पहले से जनरेट की गई फ़ाइलों को हटा देता है, इसलिए सभी पोस्ट नए स्क्रिप्ट के साथ दोबारा जनरेट होती हैं।