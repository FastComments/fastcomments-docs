WordPress VIP कोड में प्लगइन्स सक्रिय करने की सलाह देता है। कोड में सक्रिय न किया गया प्लगइन WordPress एडमिन की `Plugins` स्क्रीन पर सक्रिय किया जा सकता है।

#### कोड में सक्रिय करें

निम्नलिखित लाइन को `/client-mu-plugins/plugin-loader.php` में जोड़ें और इसे प्लगइन के समान ब्रांच पर कमिट करें:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

मुख्य फ़ाइल का पथ आवश्यक है। `wpcom_vip_load_plugin( 'fastcomments' )` `fastcomments/fastcomments.php` या `fastcomments/plugin.php` खोजता है, और प्लगइन में इनमें से कोई फ़ाइल नहीं है।

डिप्लॉयमेंट के बाद, `Plugins` स्क्रीन FastComments को कोड के माध्यम से सक्रिय दिखाती है, बिना `Activate` और `Deactivate` लिंक्स के।

सक्रियण हुक कोड में सक्रिय किए गए प्लगइन्स के लिए नहीं चलते ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/))। FastComments प्लगइन अपने सक्रियण हुक पर निर्भर नहीं करता। यह लोड होने के बाद पहली WordPress रिक्वेस्ट पर अपनी डेटाबेस टेबल्स बनाता है और अपना सिंक इवेंट शेड्यूल करता है, इसलिए इसे पहले `Plugins` स्क्रीन पर सक्रिय करने की आवश्यकता नहीं है।

#### Plugins स्क्रीन पर सक्रिय करें

`plugin-loader.php` में लाइन के बिना, प्रत्येक एनवायरनमेंट के WordPress एडमिन में `Plugins` पर जाएं और FastComments के नीचे `Activate` पर क्लिक करें। यह सक्रियण एनवायरनमेंट के डेटाबेस में संग्रहीत होता है, इसलिए किसी अन्य एनवायरनमेंट से डेटा सिंक इसे ओवरराइट कर देता है।

#### मल्टीसाइट

`wpcom_vip_load_plugin()` के साथ लोड किया गया प्लगइन मल्टीसाइट नेटवर्क के प्रत्येक साइट पर सक्रिय होता है। प्रत्येक साइट FastComments से अलग-अलग जुड़ी होती है, और कोई साइट FastComments से संपर्क नहीं करती जब तक कोई एडमिनिस्ट्रेटर उस पर FastComments सेटअप नहीं खोलता। जुड़ी हुई न होने वाली साइटें WordPress कमेंट सिस्टम बनाए रखती हैं।

प्लगइन को केवल चयनित साइटों पर लोड करने के लिए, साइट ID जांचें:

[inline-code-attrs-start title = 'चयनित नेटवर्क साइटों पर प्लगइन लोड करें'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]