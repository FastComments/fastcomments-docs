यह Joomla निर्देशों का "too long did not read" संस्करण है।

1. [latest release](https://github.com/FastComments/fastcomments-joomla/releases/latest) से `pkg_fastcomments-<version>.zip` डाउनलोड करें।
2. Joomla एडमिनिस्ट्रेटर में, `System > Install > Extensions` पर जाएँ और ZIP अपलोड करें।
3. पुष्टि संदेश में दिए लिंक से प्लगइन सेटिंग्स पर जाएँ। इंस्टॉल होने पर प्लगइन सक्षिकृत होता है।
4. [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) ([EU](https://eu.fastcomments.com/auth/my-account/api)) से अपनी Tenant ID दर्ज करें और सहेजें।
5. अपनी साइट पर कोई भी आलेख खोलें। सामग्री के नीचे टिप्पणियाँ दिखाई देंगी।

Joomla उपयोगकर्ताओं को टिप्पणियों में साइन इन कराने के लिए, अपना API Secret भी दर्ज करें और **SSO Mode** को **Secure** पर सेट करें। यह पैकेज चार मॉड्यूल (Widget, Recent Comments, Recent Discussions और Top Pages) भी इंस्टॉल करता है, जिन्हें आप किसी भी टेम्पलेट स्थिति में रख सकते हैं।

सोर्स कोड और रिलीज़ [github.com/FastComments/fastcomments-joomla](https://github.com/FastComments/fastcomments-joomla) पर उपलब्ध हैं।