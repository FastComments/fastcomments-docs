प्लगइन का **Sync and Notifications** टैब FastComments को आपके लेखों के साथ अद्यतित रखता है और नई टिप्पणियों के बारे में लेखकों को ईमेल भेजता है। दोनों सुविधाओं के लिए API Secret की आवश्यकता होती है।

<div class="screenshot white-bg">
    <div class="title">Sync and Notifications सेटिंग्स</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sync-settings.webp" alt="Sync and Notifications सेटिंग्स" />
</div>

## पेज सिंक

**Sync Pages** चालू होने पर (डिफ़ॉल्ट), कोई लेख सहेजने पर FastComments में उसका शीर्षक और URL अद्यतित हो जाता है, ताकि मॉडरेशन डैशबोर्ड और Recent Discussions तथा Top Pages मॉड्यूल वर्तमान शीर्षक दिखाएं। किसी लेख को हटाने पर—उसे ट्रैश से खाली करके—FastComments में उसकी टिप्पणियाँ भी हटा दी जाती हैं। ऐसी थ्रेड जिसे कोई अन्य लेख Thread Identifier के माध्यम से उपयोग कर रहा है, उसे हटाया नहीं जाता।

## लेखक ईमेल

**Email Authors** चालू होने पर, जब लेख पर कोई नई टिप्पणी स्वीकृत होती है तो प्लगइन उस लेख के लेखक को ईमेल भेजता है। यह Joomla की मेल सेटिंग्स का उपयोग करता है। प्लगइन एक FastComments वेबहुक के माध्यम से टिप्पणियाँ प्राप्त करता है:

1. अपने FastComments खाते में, [Settings > Webhooks](https://fastcomments.com/auth/my-account/manage-data/webhooks) पर जाएं।
2. नई और अद्यतित टिप्पणियों के लिए इस URL के साथ एक वेबहुक जोड़ें, जिसमें `example.com` को अपनी साइट के पते से बदलें:

```
https://example.com/index.php?option=com_ajax&group=content&plugin=fastcomments&format=raw
```

प्लगइन प्रत्येक अनुरोध के HMAC हस्ताक्षर को अपने API Secret से सत्यापित करता है और बिना हस्ताक्षर वाले अनुरोधों को HTTP 403 के साथ अस्वीकार कर देता है।

प्रत्येक टिप्पणी अधिकतम एक ईमेल भेजती है। मॉडरेशन के लिए रोकी गई टिप्पणी अपना ईमेल तब भेजती है जब वह स्वीकृत होती है, बशर्ते यह पोस्टिंग के एक दिन के भीतर हो। स्पैम और लेख के लेखक की टिप्पणियों पर कोई ईमेल नहीं भेजा जाता।