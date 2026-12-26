FastComments का सेटअप पूरा होने के बाद, टिप्पणियाँ अब WordPress पर सबमिट नहीं की जातीं। विजेट विज़िटर के ब्राउज़र से हर टिप्पणी FastComments को भेजता है, जहाँ उसे दिखाए जाने से पहले स्पैम के लिए जाँचा जाता है।

#### Native WordPress Comment Endpoints

प्लगइन WordPress पर टिप्पणी सबमिट करने के दो नेटिव तरीकों को ब्लॉक कर देता है। `wp-comments-post.php` पर किए गए अनुरोध और WordPress REST API के माध्यम से टिप्पणी बनाना `403` प्रतिक्रिया के साथ अस्वीकार कर दिए जाते हैं। जो बॉट सीधे इन endpoints पर पोस्ट करते हैं, वे अब `wp_comments` टेबल में rows नहीं जोड़ते।

जो स्पैम प्लगइन नेटिव WordPress कमेंट फ़ॉर्म को फ़िल्टर करते हैं, जैसे Akismet, वे FastComments के माध्यम से पोस्ट की गई टिप्पणियों की जाँच नहीं करते। स्पैम फ़िल्टरिंग इसके बजाय FastComments द्वारा की जाती है।

#### Comments Imported From WordPress

सेटअप के दौरान import प्रत्येक टिप्पणी की वही status रखता है जो WordPress में थी:

- WordPress में स्पैम के रूप में चिह्नित टिप्पणियाँ स्पैम के रूप में import की जाती हैं और छिपी रहती हैं।
- moderation के लिए लंबित टिप्पणियाँ not approved के रूप में import की जाती हैं और छिपी रहती हैं।
- trash में मौजूद टिप्पणियाँ import नहीं की जातीं।

#### Spam Detection

स्पैम डिटेक्शन डिफ़ॉल्ट रूप से सक्षम होता है और टिप्पणी पोस्ट होने पर चलता है। स्पैम के रूप में पहचानी गई टिप्पणी तब तक छिपी रहती है जब तक कोई moderator उसे `Not Spam` के रूप में चिह्नित न कर दे। व्यवस्थापकों और moderators की टिप्पणियों की जाँच नहीं की जाती।

डिटेक्टर moderation से सीखता है। किसी टिप्पणी को `Spam` के रूप में चिह्नित करना, या पहचानी गई टिप्पणी को `Not Spam` के रूप में चिह्नित करना, इसे train करता है। `Spam Filter` सेटिंग यह चुनती है कि कौन सा डिटेक्टर उपयोग किया जाए:

- `Naïve Bayes (Shared)`: एक classifier जो सभी FastComments खातों द्वारा train किया गया है।
- `Naïve Bayes (Isolated)`: एक classifier जो केवल आपके खाते की moderation क्रियाओं द्वारा train किया गया है।
- `LLM`: एक बड़ा भाषा मॉडल। यह विकल्प Flex पर उपलब्ध है, जहाँ इसका बिल उपयोग किए गए tokens के अनुसार लगता है, और Unlimited पर, जहाँ यह शामिल है।

FastComments साइट पर प्रत्येक commenter के लिए एक trust factor भी रखता है, जो इस बात पर आधारित है कि वे कितने समय से टिप्पणियाँ कर रहे हैं, उनके पास कितनी टिप्पणियाँ हैं, और क्या उनकी टिप्पणियाँ pinned की गई हैं। उच्च trust factor वाले commenters के लिए स्पैम फ़िल्टर कम सख्त होता है।

डिटेक्टर और trust factor का वर्णन [Spam Detection](/guide-moderation.html#spam-detection) में किया गया है।

#### Settings for High Spam Volume

निम्नलिखित सेटिंग्स [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) पेज पर हैं:

- `Block Spam` स्पैम जैसी दिखने वाली टिप्पणी को अस्वीकार कर देता है और commenter से उसे बदलने को कहता है। टिप्पणी सहेजी नहीं जाती और moderation queue में नहीं जाती।
- `How to Handle Repeat Comments` दोहराई गई टिप्पणियों को अनुमति देता है, उन्हें ब्लॉक करता है, या उन्हें स्पैम के रूप में चिह्नित करके moderation के लिए रोक देता है।
- `Only Auto Approve Verified Comments` उन commenters की टिप्पणियाँ छिपा देता है जिन्होंने अपना ईमेल पता सत्यापित नहीं किया है, जब तक कोई moderator उन्हें स्वीकृत न कर दे।
- `Automatically Remove Unverified Comments` उन टिप्पणियों को हटा देता है जो आपके चुने गए अवधि के बाद भी unverified रहती हैं। जिन unverified टिप्पणियों को moderator ने स्वीकृत किया है, वे रखी जाती हैं।
- `Automatically Send Profane Comments to Spam` word blacklist से मेल खाने वाली टिप्पणियों को छिपा देता है और उन्हें स्पैम के रूप में चिह्नित करता है, मेल खाए गए शब्दों को मास्क करने के बजाय।

#### Spam and the Page Cache

टिप्पणियाँ विजेट द्वारा ब्राउज़र में लोड की जाती हैं और उस HTML का हिस्सा नहीं होतीं जिसे Pagely cache करता है। स्पैम के रूप में चिह्नित या हटाई गई टिप्पणी cache purge के बिना पेज से गायब हो जाती है।