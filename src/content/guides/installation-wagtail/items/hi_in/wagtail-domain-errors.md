विजेट में निम्नलिखित जैसी एक प्राधिकरण त्रुटि दिखाई दे सकती है:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

इस त्रुटि का अर्थ है कि पेज का डोमेन आपके FastComments खाते के लिए अनुमत प्राप्त डोमेन की सूची में नहीं है।

अपने खाते के [डोमेन कॉन्फ़िगरेशन पेज](https://fastcomments.com/auth/my-account/configure-domains) पर वह डोमेन जोड़ें जिससे आपकी Wagtail साइट सर्व की जाती है। यदि प्रोजेक्ट में `Settings` → `Sites` के अंतर्गत कई साइटें हैं, या एक अलग स्टेजिंग डोमेन है, तो प्रत्येक डोमेन जोड़ें जिस पर टिप्पणियाँ लोड होनी चाहिए।

विजेट `localhost` पर बिना डोमेन के रूप में जोड़े काम करता है।