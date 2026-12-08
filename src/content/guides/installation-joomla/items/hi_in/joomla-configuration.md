प्लगइन सेटिंग्स `System > Manage > Plugins > Content - FastComments` पर हैं। मॉड्यूल प्लगइन की Tenant ID, region और SSO सेटिंग्स का उपयोग करते हैं, इसलिए इन्हें दर्ज करने के लिए यही एकमात्र स्थान है।

<div class="screenshot white-bg">
    <div class="title">प्लगइन सेटिंग्स</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-plugin-settings.webp" alt="प्लगइन सेटिंग्स" />
</div>

## Plugin टैब

| सेटिंग | विवरण |
|---|---|
| **Tenant ID** | आपकी FastComments Tenant ID, [Settings > API/SSO](https://fastcomments.com/auth/my-account/api) से। आवश्यक। |
| **API Secret** | उसी पेज से। Secure SSO, पेज सिंक और लेखक ईमेल के लिए आवश्यक। |
| **Data Region** | fastcomments.com के खातों के लिए **United States**, eu.fastcomments.com के खातों के लिए **European Union**। **Custom** समर्पित डिप्लॉयमेंट के लिए CDN URL और Site URL फ़ील्ड दिखाता है। |
| **Commenting Style** | Comments, Live Chat, Collab Chat, Collab Chat + Comments, या Image Chat। Commenting Styles देखें। |
| **Comment Counts in Listings** | श्रेणी, ब्लॉग, फ़ीचर्ड और आर्काइव व्यूज़ में प्रत्येक लेख की टिप्पणी संख्या दिखाता है। |

## Where to Show टैब

| सेटिंग | विवरण |
|---|---|
| **Who Sees Comments** | टिप्पणियाँ और संख्याएँ देखने के लिए आगंतुक को आवश्यक देखने की पहुँच स्तर। डिफ़ॉल्ट Public है। |
| **Categories** | सभी श्रेणियाँ, केवल चयनित श्रेणियाँ, या चयनित श्रेणियों को छोड़कर सभी। उपश्रेणियाँ स्वचालित रूप से शामिल नहीं होतीं। |

टिप्पणियों को किसी उपयोगकर्ता समूह तक सीमित करने के लिए **Who Sees Comments** का उपयोग करें। दाईं ओर के कॉलम में प्लगइन की अपनी **Access** सेटिंग Public ही रहनी चाहिए, क्योंकि FastComments webhooks एक अतिथि के रूप में साइट तक पहुँचते हैं।

प्रत्येक लेख लेख संपादक के अपने FastComments टैब से इन नियमों को ओवरराइड कर सकता है। Per-Article Settings देखें।

## थ्रेड पहचानकर्ता

प्रत्येक लेख की टिप्पणी थ्रेड `joomla-article-<id>` द्वारा पहचानी जाती है, जो लेख की संख्यात्मक ID का उपयोग करती है, इसलिए लेख का शीर्षक, उपनाम या श्रेणी बदलने पर भी थ्रेड वही रहता है। थ्रेड के साथ भेजा गया पेज URL लेख का कैनोनिकल URL है, जिसमें `utm_source` जैसे ट्रैकिंग पैरामीटर नहीं होते।

<sup>ध्यान दें!</sup> टिप्पणी विजेट केवल सिंगल-आर्टिकल व्यू पर रेंडर होता है। श्रेणी, ब्लॉग, फ़ीचर्ड और आर्काइव व्यूज़ में **Comment Counts in Listings** चालू होने पर टिप्पणी संख्या दिखाई जाती है।