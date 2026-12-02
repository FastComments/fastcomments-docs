टेम्पलेट एडिटर में Lesson पेज खोलने के बाद:

1. बाएँ साइडबार में `Lesson Body` सेक्शन चुनें।
2. `Add Content` पर क्लिक करें और कंटेंट टाइप के रूप में `Code` चुनें।
3. निम्नलिखित कोड को Code ब्लॉक में पेस्ट करें।
4. `Save` पर क्लिक करें।

[code-example-start config = {}; title = 'Kajabi Comments कोड'; isFunctional = false; code-example-end]

यदि स्निपेट में `tenantId: 'demo'` है, तो आप FastComments में साइन इन नहीं हैं। साइन इन करें और स्निपेट दोबारा कॉपी करें, या `demo` को अपने tenant ID से बदलें।

यह कोड कोर्स के हर lesson पेज पर रेंडर होता है। जब `urlId` सेट नहीं होता, तो विजेट वर्तमान पेज के पते को thread identifier के रूप में उपयोग करता है, इसलिए हर lesson का अलग कमेंट थ्रेड होता है।