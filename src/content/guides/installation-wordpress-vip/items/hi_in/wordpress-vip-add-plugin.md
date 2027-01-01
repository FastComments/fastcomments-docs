WordPress VIP पर प्लगइन्स को WordPress एडमिन से इंस्टॉल, अपडेट या डिलीट नहीं किया जा सकता। इन्हें एप्लिकेशन के wpcomvip GitHub रिपॉज़िटरी की `/plugins` डायरेक्टरी में उनकी फ़ाइलें कमिट करके जोड़ा जाता है ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/))। WordPress VIP प्रत्येक प्लगइन के लिए एक अलग पुल रिक्वेस्ट मांगता है।

प्रत्येक एनवायरनमेंट रिपॉज़िटरी की एक ब्रांच से डिप्लॉय होता है। ब्रांच VIP डैशबोर्ड में चयनित एनवायरनमेंट के लिए `Code > Repository Management` के अंतर्गत दिखाई जाती है। निम्नलिखित कमांड्स में, `<repository>` को रिपॉज़िटरी नाम से और `<non-production-branch>` को उस ब्रांच से बदलें जो एक नॉन-प्रोडक्शन एनवायरनमेंट पर डिप्लॉय होती है:

[inline-code-attrs-start title = 'FastComments प्लगइन जोड़ें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

यह आर्काइव [wordpress.org](https://wordpress.org/plugins/fastcomments/) की वर्तमान रिलीज़ है। यह `plugins/fastcomments` में अनपैक होता है, और प्लगइन की मुख्य फ़ाइल `plugins/fastcomments/fastcomments-wordpress-plugin.php` है।

`add/fastcomments` से नॉन-प्रोडक्शन ब्रांच के विरुद्ध एक पुल रिक्वेस्ट खोलें। इसे मर्ज करने पर कोड उस एनवायरनमेंट पर डिप्लॉय हो जाता है। टेस्टिंग के बाद, `add/fastcomments` से प्रोडक्शन पर डिप्लॉय होने वाली ब्रांच के विरुद्ध एक दूसरी पुल रिक्वेस्ट खोलें।

ये चरण उन एनवायरनमेंट्स पर लागू होते हैं जो Default Deployment का उपयोग करते हैं। Custom Deployment का उपयोग करने वाला एनवायरनमेंट कोड किसी अन्य रिपॉज़िटरी से डिप्लॉय करता है। उस स्थिति में, प्लगइन को वहाँ `/plugins` डायरेक्टरी में जोड़ें।

#### फ़ाइलसिस्टम

WordPress VIP पर एप्लिकेशन कंटेनर रीड-ओनली होते हैं, और जो प्लगइन्स लोकल फ़ाइलसिस्टम में फ़ाइलें लिखते हैं वे बदलाव के बिना काम नहीं करते ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/))। FastComments प्लगइन फ़ाइलें नहीं लिखता। यह अपनी सेटिंग्स WordPress ऑप्शन्स के रूप में और अपनी सिंक स्थिति दो डेटाबेस टेबल्स, `fastcomments_comment_ids` और `fastcomments_event_ids`, में साइट के टेबल प्रीफ़िक्स के साथ स्टोर करता है।

#### आउटबाउंड रिक्वेस्ट्स

प्लगइन और FastComments के बीच सारी कम्युनिकेशन WordPress HTTP API के माध्यम से WordPress सर्वर से `fastcomments.com`, या EU अकाउंट्स के लिए `eu.fastcomments.com`, तक आउटबाउंड HTTPS होती है। FastComments साइट पर इनबाउंड कनेक्शन नहीं खोलता।

प्लगइन ये रिक्वेस्ट्स सेटअप के दौरान, सिंक चलने के समय, जब कोई एडमिनिस्ट्रेटर प्लगइन की सिंक और SSO सेटिंग्स का उपयोग करता है, और SSO सक्षम होने पर, जब कोई WordPress यूज़र बनाया या बदला जाता है, भेजता है। पोस्ट रेंडर करते समय यह FastComments को रिक्वेस्ट्स नहीं भेजता। कमेंट्स विज़िटर का ब्राउज़र लोड करता है।