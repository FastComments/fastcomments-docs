एक `DomainConfig` ऑब्जेक्ट किसी टेनेंट के लिए एक डोमेन की कॉन्फ़िगरेशन को दर्शाता है।

`DomainConfig` ऑब्जेक्ट की संरचना इस प्रकार है:

[inline-code-attrs-start title = 'डोमेन कॉन्फ़िग संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** A domain, not a URL, like "fastcomments.com" or "www.example.com". Subdomain may be included if limiting to a subdomain is desired. Max 1000 characters. **/
    domain: string
    /** The From-Name used when sending emails. **/
    emailFromName?: string
    /** The From-Email used when sending emails. Ensure SPF is setup to allow mail.fastcomments.com to send emails as the domain used in this attribute. **/
    emailFromEmail?: string
    /** READONLY. When the object was created. **/
    createdAt: string
    /** The logo related to this domain. Used in emails. Use HTTPS. **/
    logoSrc?: string
    /** A smaller logo related to this domain. Use HTTPS. **/
    logoSrc100px?: string
    /** The unsubscribe URL used in the footer of every email sent. Must be https, on one of your configured domains or a subdomain of one. Supports a "[userId]" variable. SSO users are linked to it directly. Other users are unsubscribed by FastComments first, then redirected to it. See "For Email Customization" below. **/
    footerUnsubscribeURL?: string
    /** The headers used in every email sent. Useful for example for setting unsubscribe related headers to improve delivery. A List-Unsubscribe entry supports a "[userId]" variable and is only used for SSO users. **/
    emailHeaders?: Record<string, string>
    /** Disable all unsubscribe links. Not recommended, may hurt delivery rates. **/
    disableUnsubscribeLinks?: boolean
    /** DKIM Configuration. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'DKIM कॉन्फ़िग संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** The domain name in your DKIM record. **/
    domainName: string
    /** The DKIM key selector to use. **/
    keySelector: string
    /** The public key, in PEM format. Returned in GET responses. **/
    publicKey: string
    /** @deprecated No longer returned in API responses. Accepted on write for backwards compatibility. **/
    privateKey?: string
}
[inline-code-end]

### प्रमाणीकरण के लिए

डोमेन कॉन्फ़िगरेशन का उपयोग यह निर्धारित करने के लिए किया जाता है कि कौन सी साइटें आपके खाते के लिए FastComments विजेट को होस्ट कर सकती हैं। यह प्रमाणीकरण का एक बुनियादी रूप है, जिसका अर्थ है कि किसी भी डोमेन कॉन्फ़िगरेशन को जोड़ना या हटाना प्रोडक्शन में आपकी FastComments इंस्टॉलेशन की उपलब्धता को प्रभावित कर सकता है।

किसी ऐसे डोमेन के लिए `Domain Config` की `domain` प्रॉपर्टी को न हटाएं और न ही अपडेट करें जो वर्तमान में उपयोग में है, जब तक कि उस डोमेन को अक्षम करना आपका इरादा न हो।

इसका व्यवहार [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains) से कोई डोमेन हटाने जैसा ही है।

यह भी ध्यान दें कि `My Domains` UI से कोई डोमेन हटाने पर उस डोमेन के लिए इस UI के माध्यम से जोड़ी गई कोई भी संबंधित कॉन्फ़िगरेशन भी हट जाएगी।

### ईमेल कस्टमाइज़ेशन के लिए

ईमेल फुटर में अनसब्सक्राइब लिंक, और कई ईमेल क्लाइंट द्वारा प्रदान की जाने वाली वन-क्लिक-अनसब्सक्राइब सुविधा, इस API के माध्यम से क्रमशः `footerUnsubscribeURL` और `emailHeaders` को परिभाषित करके कॉन्फ़िगर की जा सकती है।

`footerUnsubscribeURL` को API के बिना भी सेट किया जा सकता है, [My Domains](https://fastcomments.com/auth/my-account/configure-domains) पेज पर **Show Advanced Options** के अंतर्गत, प्रत्येक डोमेन के लिए **Unsubscribe Page** सेक्शन में।

`footerUnsubscribeURL` एक `https://` URL होना चाहिए जिसका होस्ट आपके कॉन्फ़िगर किए गए डोमेन में से एक हो, या उसका कोई सबडोमेन हो। उदाहरण के लिए, यदि `example.com` कॉन्फ़िगर किया गया है, तो `https://example.com/unsubscribed` और `https://www.example.com/unsubscribed` दोनों की अनुमति है। अन्य URLs को `footer-unsubscribe-url-invalid` त्रुटि कोड के साथ अस्वीकार कर दिया जाता है।

`footerUnsubscribeURL` का व्यवहार ईमेल प्राप्त करने वाले उपयोगकर्ता पर निर्भर करता है:

- **SSO उपयोगकर्ता** सीधे आपके URL से लिंक किए जाते हैं, जिसमें `[userId]` को उनकी SSO उपयोगकर्ता आईडी से बदल दिया जाता है। उन्हें ऑप्ट-आउट करने की जिम्मेदारी आपकी साइट की होती है, उदाहरण के लिए API के माध्यम से `SSOUser` पर `optedInNotifications` को `false` सेट करके।
- **अन्य सभी उपयोगकर्ता**, जैसे अतिथि टिप्पणीकार, पहले FastComments से लिंक किए जाते हैं, क्योंकि केवल FastComments ही उनके लिए अनुरोध को सत्यापित कर सकता है। FastComments उन्हें सभी टिप्पणी अधिसूचना ईमेल से अनसब्सक्राइब करता है और फिर उन्हें आपके URL पर रीडायरेक्ट करता है, ताकि आप अपनी साइट पर पुष्टि दिखा सकें। साइन-इन की आवश्यकता नहीं है। यदि लिंक समाप्त हो गया है, तो FastComments रीडायरेक्ट करने के बजाय अपना त्रुटि पेज दिखाता है।

ईमेल क्लाइंट से वन-क्लिक अनसब्सक्राइब हर उपयोगकर्ता के लिए काम करता रहता है। जो उपयोगकर्ता SSO उपयोगकर्ता नहीं हैं, उन्हें हमेशा FastComments के `List-Unsubscribe` और `List-Unsubscribe-Post` हेडर मिलते हैं, भले ही `emailHeaders` अपने हेडर परिभाषित करता हो, क्योंकि आपके एंडपॉइंट के पास उनके अनुरोधों को सत्यापित करने का कोई तरीका नहीं है। ईमेल क्लाइंट वन-क्लिक अनुरोध बैकग्राउंड में भेजते हैं, इसलिए उन्हें कभी रीडायरेक्ट नहीं किया जाता।

### DKIM के लिए

अपने DKIM DNS रिकॉर्ड परिभाषित करने के बाद, परिभाषित संरचना का उपयोग करके अपनी DKIM कॉन्फ़िगरेशन के साथ DomainConfig को बस अपडेट करें।