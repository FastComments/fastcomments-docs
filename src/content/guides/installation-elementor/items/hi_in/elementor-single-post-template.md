Elementor के Theme Builder में बनाया गया Single Post टेम्पलेट उन पोस्ट्स के लिए थीम के टेम्पलेट को बदल देता है जिन पर वह लागू होता है। थीम का कमेंट सेक्शन Elementor टेम्पलेट का हिस्सा नहीं होता, इसलिए टेम्पलेट को Elementor के Post Comments विजेट की आवश्यकता होती है। Theme Builder और Post Comments विजेट के लिए Elementor Pro चाहिए।

#### Post Comments विजेट जोड़ें

1. WordPress एडमिन में, `Elementor > Theme Builder` पर जाएँ।
2. Single Post टेम्पलेट चुनें और `Edit` पर क्लिक करें। नया टेम्पलेट बनाने के लिए, `Single Post` के बगल में प्लस चिह्न पर क्लिक करें।
3. `Post Comments` विजेट को विजेट पैनल से उस स्थान पर खींचें जहाँ कमेंट्स दिखने चाहिए, जैसे `Post Content` विजेट के नीचे।
4. विजेट के `Content` टैब में, `Skin` को `Theme Comments` और `Source` को `Current Post` पर ही रहने दें।
5. `Publish` पर क्लिक करें। नए टेम्पलेट के लिए, एक display condition जोड़ें जो उन पोस्ट्स को चुने जिन पर यह लागू होगा, और `Save & Close` पर क्लिक करें।

`Theme Comments` विजेट की एकमात्र स्किन है। यह WordPress कमेंट टेम्पलेट आउटपुट करता है, जिसे FastComments प्लगइन FastComments विजेट से बदल देता है। `Source` को `Current Post` पर रखने से, हर पोस्ट अपनी खुद की कमेंट थ्रेड दिखाती है। `Source` को `Custom` पर रखने से, टेम्पलेट का उपयोग करने वाली हर पोस्ट उसी एक पोस्ट की थ्रेड दिखाती है जिसे आप चुनते हैं।

परिणाम जाँचने के लिए एक प्रकाशित पोस्ट खोलें। किसी टेम्पलेट में केवल एक Post Comments विजेट जोड़ें, क्योंकि प्लगइन प्रति पेज एक ही कमेंट विजेट दिखाता है।

#### यदि टेम्पलेट लागू नहीं हो रहा है

Single Post टेम्पलेट केवल उन पोस्ट्स पर लागू होता है जो अपनी पेज सेटिंग्स में `Default Template` का उपयोग करती हैं। Canvas, Full Width, या किसी अन्य टेम्पलेट पर सेट पोस्ट्स इसका उपयोग नहीं करतीं, भले ही वे display conditions से मेल खाती हों ([Create a Single Post template](https://elementor.com/help/creating-a-single-post-template-with-elementor-pro/))।