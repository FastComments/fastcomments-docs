Framer में FastComments जोड़ने का सबसे आसान तरीका FastComments कोड कंपोनेंट है। इसमें कोई कोड लिखने की ज़रूरत नहीं है, और यह स्वयं को कमेंट थ्रेड के आकार के अनुसार ढाल लेता है, इसलिए कोई निश्चित ऊँचाई (fixed heights) प्रबंधित करने की आवश्यकता नहीं होती।

1. [Framer Marketplace पर FastComments](https://www.framer.com/marketplace/components/fastcomments/) खोलें और इसे अपने प्रोजेक्ट में जोड़ें।
2. कंपोनेंट को किसी पेज पर ड्रॉप करें। हर ब्लॉग पोस्ट या अन्य CMS आइटम को अपना अलग थ्रेड देने के लिए, इसे CMS collection page template पर ड्रॉप करें।
3. कंपोनेंट चयनित होने पर, दाईं ओर के प्रॉपर्टीज़ पैनल में **Tenant ID** सेट करें। आप अपना Tenant ID [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret) पर पा सकते हैं।
4. [अपनी साइट का डोमेन अपने FastComments खाते में जोड़ें](https://fastcomments.com/auth/my-account/configure-domains), जिसमें आपका `framer.website` या `framer.app` डोमेन शामिल है यदि आप उसका उपयोग करते हैं, और फिर अपनी साइट प्रकाशित (publish) करें।

<div class="screenshot white-bg">
    <div class="title">FastComments कंपोनेंट प्रॉपर्टीज़</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="FastComments कंपोनेंट प्रॉपर्टीज़" />
</div>

Framer कैनवस कंपोनेंट के लिए एक प्लेसहोल्डर दिखाता है। लाइव विजेट Preview में और आपकी प्रकाशित साइट पर चलता है।

कंपोनेंट का सोर्स [GitHub](https://github.com/FastComments/fastcomments-framer) पर उपलब्ध है, यदि आप इसे मैन्युअल रूप से एक नई कोड फ़ाइल में पेस्ट करना चाहें।