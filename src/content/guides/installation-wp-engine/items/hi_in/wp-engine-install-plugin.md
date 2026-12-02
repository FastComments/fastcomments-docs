वर्डप्रेस एडमिन में, `Plugins > Add Plugin` पर जाएँ, `FastComments` खोजें, `Install Now` पर क्लिक करें, और फिर `Activate` करें। प्लगइन को [wordpress.org](https://wordpress.org/plugins/fastcomments/) से भी डाउनलोड किया जा सकता है और `Plugins > Add Plugin > Upload Plugin` के माध्यम से अपलोड किया जा सकता है।

सक्रियण के बाद, एडमिन मेन्यू में `FastComments` पर क्लिक करें। सेटअप पूछता है कि आपका खाता EU में है या नहीं, साइट को एक FastComments खाते से जोड़ता है, और साइट की मौजूदा वर्डप्रेस टिप्पणियों को अपलोड कर सकता है। अपलोड पूरा होने तक सेटअप पेज खुला रखें। प्रत्येक सेटअप चरण, साथ ही मॉडरेशन, नोटिफिकेशन और SSO, [WordPress guide](/guide-installation-wordpress.html) में वर्णित हैं।

#### WP Engine Plugin Policies

FastComments, WP Engine की [अस्वीकृत प्लगइन्स की सूची](https://wpengine.com/support/disallowed-plugins/) में नहीं है। WP Engine कहता है कि यह सूची अस्वीकृत प्लगइन्स के लिए एकमात्र प्रामाणिक स्रोत है।

#### Network Requirements

प्लगइन और FastComments के बीच सारा संचार वर्डप्रेस सर्वर से `fastcomments.com` (EU खातों के लिए `eu.fastcomments.com`) की ओर आउटबाउंड HTTPS होता है। टिप्पणियाँ वर्डप्रेस सर्वर द्वारा FastComments को पोल करने से वर्डप्रेस में वापस सिंक होती हैं, इसलिए FastComments साइट की ओर इनबाउंड कनेक्शन नहीं खोलता है।

प्लगइन का सेटअप पेज साइट पर `/wp-json/fastcomments/v1/api/` के अंतर्गत एडमिन-केवल REST API रूट को कॉल करता है, जिसे `/index.php?rest_route=/fastcomments/v1/api/...` के रूप में रिक्वेस्ट किया जाता है। ये रूट केवल लॉग-इन किए हुए एडमिनिस्ट्रेटरों से रिक्वेस्ट स्वीकार करते हैं।