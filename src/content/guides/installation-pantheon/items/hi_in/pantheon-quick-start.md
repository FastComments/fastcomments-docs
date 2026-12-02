कोड Dev पर्यावरण में जोड़ा जाता है और Test तथा Live पर डिप्लॉय किया जाता है। प्रत्येक पर्यावरण का अपना डेटाबेस होता है, इसलिए प्लगइन या मॉड्यूल को प्रत्येक पर्यावरण पर सक्रिय और कॉन्फ़िगर किया जाता है।

#### WordPress

1. Dev पर्यावरण को SFTP कनेक्शन मोड पर सेट करें, Dev साइट के WordPress डैशबोर्ड में `Plugins > Add New` से FastComments प्लगइन इंस्टॉल करें, और Pantheon Site Dashboard में परिवर्तन कमिट करें।
2. कोड को Test और Live पर डिप्लॉय करें, और Live पर प्लगइन सक्रिय करें।
3. Live पर FastComments सेटअप चलाएँ।
4. वैकल्पिक रूप से, प्लगइन की `Advanced Settings` में `Sync Interval` के रूप में `Every hour` चुनें। Pantheon Cron हर घंटे WP-Cron चलाता है।

#### Drupal

1. साइट रिपॉज़िटरी के लोकल क्लोन में `composer require drupal/fcom` चलाएँ, `composer.json` और `composer.lock` कमिट करें, और Dev पर पुश करें।
2. `terminus drush <site>.dev -- en fastcomments -y` के साथ मॉड्यूल सक्षम करें, और इसे `/admin/config/content/fastcomments` पर कॉन्फ़िगर करें।
3. कोड को Test और Live पर डिप्लॉय करें, फिर प्रत्येक पर्यावरण पर मॉड्यूल सक्षम और कॉन्फ़िगर करें।

#### दोनों

साइट का कस्टम डोमेन और आपके द्वारा उपयोग किए जाने वाले `pantheonsite.io` डोमेन [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) पर जोड़ें। Global CDN सेटिंग्स में कोई बदलाव करने की आवश्यकता नहीं है।