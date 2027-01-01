1. FastComments प्लगइन को एप्लिकेशन के wpcomvip GitHub रिपॉजिटरी की `/plugins` डायरेक्टरी में जोड़ें, जैसा कि [Add the Plugin to the Repository](#wordpress-vip-add-plugin) में वर्णित है।
2. `/client-mu-plugins/plugin-loader.php` में `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` जोड़कर इसे सक्रिय करें।
3. प्रोडक्शन डेटाबेस की कॉपियों को प्रोडक्शन कमेंट थ्रेड्स में पोस्ट होने से रोकने के लिए, `/vip-config/vip-config.php` में नॉन-प्रोडक्शन वातावरणों के लिए `FASTCOMMENTS_SAFE_MODE` परिभाषित करें, जैसा कि [Environments and Data Sync](#wordpress-vip-environments) में वर्णित है।
4. परिवर्तनों को उस ब्रांच में मर्ज करें जो नॉन-प्रोडक्शन वातावरण में डिप्लॉय होती है, उन्हें टेस्ट करें, और फिर उन्हें उस ब्रांच में मर्ज करें जो प्रोडक्शन में डिप्लॉय होती है।
5. प्रोडक्शन वातावरण के WordPress एडमिन में, मेनू में `FastComments` पर क्लिक करें और सेटअप पूरा करें।
6. [डोमेन कॉन्फ़िगरेशन पेज](https://fastcomments.com/auth/my-account/configure-domains) पर साइट के डोमेन जोड़ें।
7. उन पोस्ट्स का पेज कैश पर्ज करें जिन्हें नया कमेंट सेक्शन तुरंत दिखाना चाहिए। अन्य पेज तब अपडेट होते हैं जब उनकी कैश एंट्री समाप्त हो जाती है, जो डिफ़ॉल्ट रूप से 30 मिनट बाद होती है।