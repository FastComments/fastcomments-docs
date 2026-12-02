FastComments विजेट केवल उन डोमेन पर लोड होता है जो आपके खाते के [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) पर सूचीबद्ध हैं। वे सभी डोमेन जोड़ें जिन पर साइट खोली जाती है, जिनमें production, staging, और preview hostnames शामिल हैं।

#### Preview URLs

बिना primary domain वाला ऐप preview मोड में `*.pressdns.com` सबडोमेन पर सर्व किया जाता है, और preview URLs पर सभी कैशिंग अक्षम रहती है ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))। किसी preview URL पर FastComments का परीक्षण करने के लिए, उस hostname को domain configuration page पर जोड़ें।

#### Staging Sites

Pagely staging साइट एक अलग ऐप होती है जिसका अपना primary domain होता है, आमतौर पर `staging.example.com` जैसा कोई सबडोमेन ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))। Staging डोमेन को domain configuration page पर जोड़ें।

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) फ़ाइलों और डेटाबेस दोनों की कॉपी बनाता है, इसलिए production से क्लोन की गई staging साइट FastComments प्लगइन की सेटिंग्स बरकरार रखती है। Staging साइट तब वही FastComments खाता उपयोग करती है और production की तरह वही कमेंट थ्रेड लोड करती है, क्योंकि प्लगइन प्रत्येक थ्रेड को WordPress post ID से पहचानता है। Staging पर पोस्ट किए गए कमेंट production साइट पर दिखाई देते हैं। परीक्षण के बाद FastComments moderation page से परीक्षण कमेंट हटा दें।

कॉपी किए गए डेटाबेस में वह टोकन भी होता है जो प्लगइन को FastComments से जोड़ता है, इसलिए staging साइट उसी खाते के साथ अपना कमेंट सिंक चलाती है। जब परीक्षण न हो रहा हो, तो staging पर प्लगइन को निष्क्रिय (deactivate) कर दें। इसे निष्क्रिय करने से टोकन staging डेटाबेस से हट जाता है और वहाँ सिंक रुक जाता है। इससे production साइट पर कोई प्रभाव नहीं पड़ता।

#### Domain Aliases

यदि साइट Atomic में ऐप के `Domains` टैब के अंतर्गत जोड़े गए अतिरिक्त डोमेन पर प्रतिक्रिया देती है ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), जैसे `www.example.com`, तो प्रत्येक alias को भी domain configuration page पर जोड़ें।