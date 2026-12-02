FastComments विजेट केवल उन डोमेन पर लोड होता है जो आपके खाते के [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) पर सूचीबद्ध हैं। वह हर डोमेन जोड़ें जिस पर साइट खोली जाती है।

#### Environment Domains

एक WP Engine साइट में Production, Staging, और Development एनवायरमेंट हो सकते हैं। प्रत्येक एनवायरमेंट का एक डिफ़ॉल्ट डोमेन `environmentname.wpenginepowered.com` प्रारूप में होता है ([Manage Sites and Environments](https://wpengine.com/support/environments/))। डोमेन कॉन्फ़िगरेशन पेज पर निम्नलिखित जोड़ें:

- Production एनवायरमेंट के कस्टम डोमेन, जैसे `example.com` और `www.example.com`।
- प्रत्येक उस staging या development एनवायरमेंट का `environmentname.wpenginepowered.com` डोमेन जहाँ प्लगइन सक्रिय है।
- Production का `environmentname.wpenginepowered.com` डोमेन, यदि कस्टम डोमेन जोड़े जाने से पहले साइट उस डोमेन पर खोली जाती है।

#### Copying Environments

User Portal में `Push to` या `Pull from` से बनाई गई कॉपी में डेटाबेस शामिल होता है जब आप `Full` चुनते हैं, या डेटाबेस टेबल्स चयनित करके `Custom` चुनते हैं ([Copy an Environment](https://wpengine.com/support/copy-site/))। डेटाबेस में FastComments प्लगइन की सेटिंग्स होती हैं, इसलिए production से कॉपी किया गया कोई staging एनवायरमेंट वही FastComments खाता उपयोग करता है और production के समान कमेंट थ्रेड्स लोड करता है, क्योंकि प्लगइन प्रत्येक थ्रेड की पहचान WordPress पोस्ट ID से करता है। Staging पर पोस्ट किए गए कमेंट production साइट पर दिखाई देते हैं। टेस्टिंग के बाद FastComments मॉडरेशन पेज से टेस्ट कमेंट हटा दें।

कॉपी किए गए डेटाबेस में वह टोकन भी होता है जो प्लगइन को FastComments से जोड़ता है, इसलिए कॉपी उसी खाते के साथ अपना कमेंट सिंक चलाती है। जब टेस्ट नहीं किया जा रहा हो, तो staging और development एनवायरमेंट पर प्लगइन को निष्क्रिय (deactivate) कर दें। इसे निष्क्रिय करने से टोकन उस एनवायरमेंट के डेटाबेस से हट जाता है और वहाँ सिंक रुक जाता है। इससे production साइट पर कोई प्रभाव नहीं पड़ता।

WP Engine की कॉन्फ़िगरेशन, जैसे cache exclusions, एनवायरमेंट के बीच कॉपी नहीं होती। प्रत्येक एनवायरमेंट पर `Alternate cron` टॉगल अलग-अलग जाँचें।