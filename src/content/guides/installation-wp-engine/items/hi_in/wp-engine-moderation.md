टिप्पणियों का मॉडरेशन WordPress एडमिन की `Comments` स्क्रीन के बजाय FastComments के [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) पेज पर किया जाता है। WordPress एडमिन में FastComments प्लगइन पेज इसी से लिंक करता है। पूरा संदर्भ [Moderation guide](/guide-moderation.html) है।

#### कितनी समीक्षा होगी, यह चुनना

समीक्षा की जाने वाली टिप्पणियों की संख्या [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) पेज पर अप्रूवल सेटिंग्स पर निर्भर करती है:

- `Automatically Approve Comments` टिप्पणियों को पोस्ट होते ही दिखाती है, जब तक कि वे स्पैम के रूप में न पहचानी जाएँ। यह सेटिंग बंद होने पर हर टिप्पणी तब तक छिपी रहती है जब तक कोई मॉडरेटर उसे अप्रूव न कर दे।
- `Only Auto Approve For Approved Users` केवल टिप्पणीकार की पहली टिप्पणी के अप्रूवल की मांग करती है। उनकी एक टिप्पणी अप्रूव होने के बाद, उनकी बाद की टिप्पणियाँ बिना समीक्षा दिखाई जाती हैं।
- `Only Auto Approve Verified Comments` केवल उन टिप्पणीकारों की टिप्पणियों के लिए अप्रूवल की मांग करती है जिन्होंने अपना ईमेल पता सत्यापित नहीं किया है।
- `Automatically Un-Approve Flagged Comments` टिप्पणी को आपके द्वारा निर्धारित संख्या में पाठकों द्वारा फ्लैग किए जाने के बाद छिपा देती है, ताकि पाठक किसी मॉडरेटर को दिखने से पहले टिप्पणी हटा सकें।

ये सेटिंग्स [How Approvals Work](/guide-moderation.html#moderation-approvals) और [Flagging](/guide-moderation.html#flagging) में वर्णित हैं।

#### कतार से गुजरना

- बल्क एक्शन चयनित सभी टिप्पणियों को अप्रूव, डिलीट, स्पैम के रूप में चिह्नित, या समीक्षित के रूप में चिह्नित करते हैं। `Select All` को केवल वर्तमान पेज की टिप्पणियों तक सीमित रखने के बजाय वर्तमान फ़िल्टर से मेल खाने वाली हर टिप्पणी तक बढ़ाया जा सकता है। देखें [Bulk Actions](/guide-moderation.html#bulk-actions)।
- किसी टिप्पणीकार को उनकी किसी भी टिप्पणी से, ईमेल पते या IP पते द्वारा, स्थायी रूप से या शैडो बैन के साथ बैन किया जा सकता है। देखें [Banning Users](/guide-moderation.html#banning-users)।
- मॉडरेशन पेज में [keyboard shortcuts](/guide-moderation.html#keyboard-shortcuts), [filters](/guide-moderation.html#filters), और [search](/guide-moderation.html#search) हैं।
- अश्लीलता को स्वचालित रूप से एक शब्द ब्लैकलिस्ट के उपयोग से छिपाया जाता है जिसे आप संपादित कर सकते हैं। देखें [Masking Profanity](/guide-moderation.html#profanity-mask)।

मॉडरेशन एक्शन पेज खोले हुए विज़िटरों पर तुरंत लागू होते हैं। WP Engine कैश को साफ़ करने की आवश्यकता नहीं है, क्योंकि टिप्पणियाँ कैश किए गए HTML का हिस्सा नहीं होतीं।

#### ईमेल द्वारा मॉडरेशन

एडमिनिस्ट्रेटर और मॉडरेटर दैनिक, साप्ताहिक, या मासिक डाइजेस्ट ईमेल प्राप्त कर सकते हैं। डाइजेस्ट समीक्षा की जाने वाली तीन सबसे हालिया टिप्पणियों की सूची देता है। प्रत्येक में लिंक होते हैं जो उसे अप्रूव करते हैं, स्पैम के रूप में चिह्नित करते हैं, या बिना लॉग इन किए उत्तर देने के लिए खोलते हैं। आवृत्ति [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications) पेज पर सेट की जाती है। देखें [Moderation Via Email](/guide-moderation.html#moderation-via-email)।

ये ईमेल FastComments द्वारा भेजे जाते हैं और WordPress साइट की ईमेल कॉन्फ़िगरेशन का उपयोग नहीं करते।

#### पोस्ट से मॉडरेशन

लॉग इन किया हुआ मॉडरेटर पोस्ट पर ही टिप्पणी थ्रेड से टिप्पणी पर कार्रवाई कर सकता है: पिन करना, संपादित करना, डिलीट करना, डिलीट करके टिप्पणीकार को बैन करना, अप्रूव या छिपाना, और स्पैम या नॉन-स्पैम के रूप में चिह्नित करना। टिप्पणी क्षेत्र के शीर्ष पर मेनू में `Close Thread` उस पोस्ट पर नई टिप्पणियाँ रोक देता है। देखें [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget)।

WordPress एडिटर में `Allow comments` बंद वाली पोस्ट अपनी मौजूदा टिप्पणियाँ केवल-पढ़ने योग्य रूप में दिखाती है।

#### काम का बंटवारा

- मॉडरेटर [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) पेज पर नाम और ईमेल पते के साथ जोड़े जाते हैं। उन्हें WP Engine साइट पर WordPress खाते की आवश्यकता नहीं होती। देखें [Adding Moderators](/guide-moderation.html#moderators-adding)।
- जब प्लगइन का SSO विकल्प सक्षम होता है, तो WordPress उपयोगकर्ता अपने WordPress खाते से टिप्पणी विजेट में लॉग इन होते हैं। अपने WordPress एडमिनिस्ट्रेटरों को [Users & Administrators](https://fastcomments.com/auth/my-account/users) में और अपने मॉडरेटरों को उनी ईमेल पतों के साथ Comment Moderators में जोड़ें।
- मॉडरेटर पेज प्रत्येक मॉडरेटर के लिए अप्रूव, समीक्षित, डिलीट, संपादित और स्पैम के रूप में चिह्नित टिप्पणियों की संख्या, और बैन किए गए उपयोगकर्ताओं की संख्या दिखाता है। देखें [Moderator Stats](/guide-moderation.html#moderator-stats)।
- [Moderation Groups](/guide-moderation.html#moderation-groups) यह सीमित करते हैं कि कोई मॉडरेटर कौन सी टिप्पणियाँ देखता है।

#### स्वचालित और प्रबंधित मॉडरेशन

[AI Agents](/guide-ai-agents.html) नई टिप्पणी या फ्लैग थ्रेशोल्ड जैसी घटनाओं का जवाब देते हैं और स्पैम चिह्नित कर सकते हैं, उपयोगकर्ताओं को बैन कर सकते हैं, और उत्तर लिख सकते हैं। प्रत्येक एजेंट ड्राई रन मोड में शुरू होता है, जिसमें वह बिना कार्रवाई किए उन कार्रवाइयों को रिकॉर्ड करता है जो वह करता।

[Human Moderation Services](/guide-moderation.html#human-moderation-services) आपकी दिशानिर्देशों के अंतर्गत FastComments मॉडरेटरों द्वारा आपकी कतार का मॉडरेशन है।