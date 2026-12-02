WordPress एडमिन में, `Plugins > Add Plugin` पर जाएँ, `FastComments` खोजें, `Install Now` पर क्लिक करें, और फिर `Activate` करें। प्लगइन को [wordpress.org](https://wordpress.org/plugins/fastcomments/) से भी डाउनलोड किया जा सकता है और `Plugins > Add Plugin > Upload Plugin` के ज़रिए अपलोड किया जा सकता है।

एक्टिवेशन के बाद, एडमिन मेन्यू में `FastComments` पर क्लिक करें। सेटअप पूछता है कि आपका खाता EU में है या नहीं, साइट को एक FastComments खाते से जोड़ता है, और साइट की मौजूदा WordPress टिप्पणियों को अपलोड कर सकता है। अपलोड पूरा होने तक सेटअप पेज खुला रखें। प्रत्येक सेटअप चरण, साथ ही मॉडरेशन, नोटिफिकेशन, और SSO, [WordPress गाइड](/guide-installation-wordpress.html) में वर्णित हैं।

#### Pagely प्लगइन नीतियाँ

FastComments Pagely की [अस्वीकृत प्लगइन्स की सूची](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) में नहीं है।

Pagely [WordPress प्लगइन्स को स्वतः अपडेट करता है](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), इसलिए FastComments प्लगइन के नए रिलीज़ बिना मैनुअल अपडेट के इंस्टॉल हो जाते हैं।

#### नेटवर्क आवश्यकताएँ

प्लगइन और FastComments के बीच सारी संचार WordPress सर्वर से `fastcomments.com`, या EU खातों के लिए `eu.fastcomments.com` की ओर आउटबाउंड HTTPS होती है। टिप्पणियाँ WordPress सर्वर द्वारा FastComments को पोल करने से WordPress में वापस सिंक होती हैं, इसलिए FastComments साइट की ओर इनबाउंड कनेक्शन नहीं खोलता। Pagely केवल [बाहरी सिस्टमों से इनबाउंड कनेक्शन](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM) के लिए सपोर्ट टिकट और अपने WAF में IP अलाउलिस्ट प्रविष्टि की माँग करता है, इसलिए FastComments के लिए Pagely सपोर्ट से कोई अनुरोध आवश्यक नहीं है।