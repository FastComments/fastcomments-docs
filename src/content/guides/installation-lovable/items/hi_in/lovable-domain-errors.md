विजेट निम्नलिखित जैसी एक प्राधिकरण त्रुटि दिखा सकता है:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

यह त्रुटि इसका मतलब है कि पेज का डोमेन आपके FastComments खाते के लिए अनुमत प्राप्त डोमेन की सूची में नहीं है।

अपने खाते के [डोमेन कॉन्फ़िगरेशन पेज](https://fastcomments.com/auth/my-account/configure-domains) पर प्रत्येक डोमेन जोड़ें जिस पर टिप्पणियाँ लोड होनी चाहिए:

- प्रकाशित पता, जिसका रूप `your-app.lovable.app` होता है। Business और Enterprise प्लान वाले वर्कस्पेस `app-name.workspace-subdomain.lovable.app` रूप के पते का उपयोग कर सकते हैं।
- आपका कस्टम डोमेन, यदि ऐप का कोई है। Lovable सशुल्क प्लान पर कस्टम डोमेन प्रदान करता है। जब कोई कस्टम डोमेन प्राथमिक डोमेन के रूप में सेट होता है, तो `lovable.app` पता और ऐप के अन्य डोमेन उसी पर रीडायरेक्ट हो जाते हैं।
- पूर्वावलोकन, यदि विजेट वहाँ भी लोड होना चाहिए। पूर्वावलोकन का अपना पता होता है। पूर्वावलोकन को एक नए टैब में खोलें और ब्राउज़र के पता बार से होस्ट नाम कॉपी करें।

पूरा होस्ट नाम जोड़ें, जिसमें `lovable.app` से पहले का भाग शामिल है। केवल `lovable.app` अकेला न जोड़ें, क्योंकि अन्य Lovable उपयोगकर्ताओं के ऐप उसी डोमेन पर प्रकाशित होते हैं।

यदि आप Lovable प्रोजेक्ट सेटिंग्स में URL सबडोमेन बदलते हैं, तो प्रकाशित ऐप एक नए `lovable.app` पते पर चला जाता है। नया पता अपने FastComments खाते में जोड़ें।