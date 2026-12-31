स्टाइलिंग और विजेट विकल्प [Customization Documentation](/guide-customizations-and-configuration.html) में वर्णित हैं।

कोड में सेट किए गए विकल्प Smart Snippet में `window.fcConfigs` के अंदर की ऑब्जेक्ट में, `tenantId` के बगल में जाते हैं। जिन विकल्पों के लिए कोड की आवश्यकता नहीं है, उन्हें [Widget Customization UI](https://fastcomments.com/auth/my-account/customize-widget) में सेट किया जा सकता है, बिना स्निपेट में बदलाव किए।

## डार्क बैकग्राउंड

विजेट डार्क पेज बैकग्राउंड का पता लगाता है और हल्के टेक्स्ट पर स्विच करता है। यदि पहचान ब्लॉग के डिज़ाइन से मेल नहीं खाती, तो कोड में `hasDarkBackground` सेट करें। [Supporting Dark Backgrounds](/guide-customizations-and-configuration.html#has-dark-background) देखें।

## कस्टम CSS

विजेट एक iframe के अंदर रेंडर होता है, इसलिए DropInBlog की ब्लॉग डिज़ाइन सेटिंग्स और आपकी वेबसाइट का CSS इस पर लागू नहीं होता। Widget Customization UI में `Custom CSS` के अंतर्गत विजेट के लिए स्टाइल जोड़ें, या उन्हें `customCSS` विकल्प के साथ पास करें। [Custom Styling](/guide-customizations-and-configuration.html#custom-css) देखें।