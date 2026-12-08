SSO, यानी single sign-on के साथ, आपकी Joomla साइट पर लॉग इन उपयोगकर्ता अपने Joomla खाते के तहत टिप्पणी करते हैं। बनाने के लिए कोई अलग खाते नहीं होते और चलाने के लिए कोई user sync नहीं होती। सेटिंग्स प्लगइन के **Single Sign-On** टैब पर हैं।

<div class="screenshot white-bg">
    <div class="title">Single Sign-On सेटिंग्स</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Single Sign-On सेटिंग्स" />
</div>

## SSO मोड

### None

डिफ़ॉल्ट। विज़िटर अतिथि (guest) के रूप में या FastComments खाते से टिप्पणी करते हैं।

### Secure

प्रत्येक उपयोगकर्ता की पहचान को आपके API Secret के साथ [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC) का उपयोग करके साइन करता है, ताकि FastComments इसे सत्यापित कर सके। यह एकमात्र मोड है जो किसी विज़िटर को दूसरे उपयोगकर्ता के रूप में पोस्ट करने से रोकता है, और API Secret सेट होने के बाद यह अनुशंसित मोड है। API Secret दर्ज होने तक, Secure मोड None की तरह काम करता है, इसलिए विजेट कभी भी लॉग इन उपयोगकर्ताओं से दोबारा लॉग इन करने के लिए नहीं कहता।

### Simple

उपयोगकर्ता का नाम, ईमेल और अवतार बिना हस्ताक्षर के FastComments को भेजता है। API Secret की आवश्यकता नहीं है।

## अन्य सेटिंग्स

| सेटिंग | विवरण |
|---|---|
| **Commenter Name** | टिप्पणियों पर Joomla **Name** या **Username** दिखाएँ। |
| **Gravatar Avatars** | प्रत्येक उपयोगकर्ता के Gravatar को उनके अवतार के रूप में उपयोग करें। Gravatar URL में उपयोगकर्ता के ईमेल पते का हैश होता है। |

Joomla Super Users को FastComments को व्यवस्थापक (administrators) के रूप में भेजा जाता है, ताकि वे टिप्पणी विजेट से मॉडरेट कर सकें। विजेट के लॉगिन और लॉगआउट लिंक Joomla के लॉगिन पेज और लॉगआउट टास्क पर जाते हैं और उपयोगकर्ता को लेख पर वापस ले आते हैं।

<sup>(वैकल्पिक)</sup> अपने व्यवस्थापकों को [Users & Administrators](https://fastcomments.com/auth/my-account/users) में और मॉडरेटरों को [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) में जोड़ें ताकि उनके लिए आँकड़ा ट्रैकिंग सक्षम हो सके।

## उपयोगकर्ता डेटा बदलना

उपयोगकर्ता डेटा के साइन होने से पहले, प्लगइन `onFastCommentsUserData` इवेंट डिस्पैच करता है। कोई प्लगइन डेटा बदल सकता है, उदाहरण के लिए किसी उपयोगकर्ता समूह के लिए `displayLabel` जोड़ने या `isModerator` सेट करने के लिए। इवेंट के आर्ग्युमेंट हैं: `subject` (Joomla उपयोगकर्ता), `userData` और `mode` (`secure` या `simple`)। [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) में एक उदाहरण प्लगइन है।

SSO सामान्य रूप से कैसे काम करता है, इसके लिए कस्टमाइज़ेशन दस्तावेज़ों का [SSO अनुभाग](/guide-customizations-and-configuration.html#sso) देखें।