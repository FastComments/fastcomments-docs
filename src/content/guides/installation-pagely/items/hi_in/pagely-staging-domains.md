FastComments विजेट केवल उन डोमेन पर लोड होता है जो आपके खाते के [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) पर सूचीबद्ध हैं। वे सभी डोमेन जोड़ें जिन पर साइट खोली जाती है, जिनमें production, staging, और preview hostnames शामिल हैं।

#### Preview URLs

बिना primary domain वाला ऐप preview mode में `*.pressdns.com` सबडोमेन पर सर्व किया जाता है, और preview URLs पर सभी कैशिंग अक्षम रहती है ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode))। किसी preview URL पर FastComments का परीक्षण करने के लिए, उस hostname को domain configuration page पर जोड़ें।

#### Staging Sites

Pagely staging साइट एक अलग ऐप होती है जिसका अपना primary domain होता है, आमतौर पर `staging.example.com` जैसा कोई सबडोमेन ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment))। Staging डोमेन को domain configuration page पर जोड़ें।

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) फ़ाइलों और डेटाबेस दोनों की प्रतिलिपि बनाता है, इसलिए production से क्लोन की गई staging साइट FastComments प्लगइन की सेटिंग्स और उस टोकन को बनाए रखती है जो प्लगइन को आपके FastComments खाते से जोड़ता है। Staging साइट production जैसी ही कमेंट थ्रेड्स लोड करती है, क्योंकि प्लगइन हर थ्रेड की पहचान WordPress post ID से करता है।

संस्करण 3.20.0 से, प्लगइन यह पता लगाता है कि साइट उस पते से भिन्न पते पर चल रही है जहाँ वह जुड़ी थी। वह उस साइट पर कमेंट्स और यूज़र्स को सिंक करना बंद कर देता है और WordPress एडमिन में तीन विकल्पों वाला एक नोटिस दिखाता है:

- `This is a copy`: सिंक बंद रहता है और इस साइट पर कमेंट्स केवल-पढ़ने योग्य (read-only) होते हैं। Staging साइट के लिए इसका उपयोग करें।
- `The site moved`: कनेक्शन इस पते पर स्थानांतरित हो जाता है और यहाँ सिंक फिर से शुरू हो जाता है। पुराने पते वाली साइट सिंक करना बंद कर देती है।
- `This is a new site`: साइट FastComments से डिस्कनेक्ट हो जाती है और सेटअप फिर से शुरू होता है। WordPress में कमेंट्स सुरक्षित रहते हैं।

जब तक कोई एडमिनिस्ट्रेटर विकल्प नहीं चुनता, staging साइट के विज़िटर कमेंट्स पोस्ट कर सकते हैं, और वे कमेंट्स production साइट पर दिखाई देते हैं। अपवाद वह साइट है जहाँ WordPress `production` के अलावा कोई अन्य environment type रिपोर्ट करता है। वहाँ विकल्प चुनने से पहले कमेंट्स केवल-पढ़ने योग्य रहते हैं। नए staging पते पर हर क्लोन के बाद `This is a copy` चुनें।

पते की परवाह किए बिना किसी साइट को paused रखने के लिए, उसके `wp-config.php` में `define('FASTCOMMENTS_SAFE_MODE', true);` जोड़ें। इस लाइन को हटाए जाने तक सिंक बंद रहता है और कमेंट्स केवल-पढ़ने योग्य रहते हैं।

#### Domain Aliases

यदि साइट Atomic में ऐप के `Domains` टैब के अंतर्गत जोड़े गए अतिरिक्त डोमेन पर प्रतिक्रिया देती है ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), जैसे `www.example.com`, तो हर एलियास को भी domain configuration page पर जोड़ें।