Kinsta साइटें मानक WordPress प्लगइन इंस्टॉलर का उपयोग करती हैं। MyKinsta पहले से इंस्टॉल प्लगइन्स को अपडेट, सक्रिय और निष्क्रिय कर सकता है, लेकिन नए प्लगइन्स WordPress से इंस्टॉल किए जाते हैं।

#### WordPress से इंस्टॉल करें

1. साइट के WordPress डैशबोर्ड में लॉग इन करें।
2. `Plugins > Add New` पर जाएँ और `FastComments` खोजें।
3. `Install Now` पर क्लिक करें, फिर `Activate` पर क्लिक करें।

प्लगइन को [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) से भी डाउनलोड किया जा सकता है और `Plugins > Add New > Upload Plugin` के माध्यम से अपलोड किया जा सकता है।

FastComments Kinsta की [प्रतिबंधित और असंगत प्लगइन्स की सूची](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) में नहीं है, इसलिए Kinsta इंस्टॉलेशन को ब्लॉक नहीं करता।

#### सेटअप चलाएँ

WordPress के बाएँ नेविगेशन में `FastComments` पर क्लिक करें और सेटअप चरणों का पालन करें। सेटअप आपका FastComments खाता बनाता या उससे कनेक्ट करता है, पूछता है कि खाता EU में होस्ट किया गया है या नहीं, और मौजूदा WordPress टिप्पणियों को अपलोड कर सकता है। चरण [WordPress गाइड](/guide-installation-wordpress.html) में वर्णित हैं।

सेटअप लाइव एनवायरनमेंट पर चलाएँ, जिसमें साइट की वर्तमान टिप्पणियाँ होती हैं। Kinsta स्टेजिंग एनवायरनमेंट पर परीक्षण करने से पहले `Staging Environments and Domains` देखें।

#### नेटवर्क आवश्यकताएँ

प्लगइन द्वारा किए गए सभी अनुरोध Kinsta सर्वर से `fastcomments.com` को, या EU खातों के लिए `eu.fastcomments.com` को आउटबाउंड HTTPS अनुरोध होते हैं। `/wp-json/fastcomments/v1/api/` के अंतर्गत प्लगइन के REST रूट प्लगइन के एडमिन पेजों द्वारा उपयोग किए जाते हैं और उनके लिए व्यवस्थापक (administrator) आवश्यक है। किसी इनबाउंड फ़ायरवॉल नियम या Kinsta कॉन्फ़िगरेशन परिवर्तन की आवश्यकता नहीं है।