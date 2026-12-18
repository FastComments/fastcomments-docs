#### आपके कोर्सेस में कमेंट्स कैसे दिखाई देते हैं

एक बार LTI इंटीग्रेशन सक्षम हो जाने और External App इंस्टॉल हो जाने के बाद, FastComments आपके द्वारा कॉन्फ़िगर किए गए placements के आधार पर स्वचालित रूप से काम करता है:

#### Assignment View

यदि **Assignment View** placement सक्षम है, तो कमेंट्स कोर्स के हर assignment के नीचे स्वचालित रूप से दिखाई देते हैं। छात्र और इंस्ट्रक्टर जब कोई assignment देखते हैं, तो उन्हें एक threaded कमेंट सेक्शन दिखाई देता है। प्रत्येक assignment के लिए कोई अतिरिक्त सेटअप की आवश्यकता नहीं है।

प्रत्येक assignment को अपना अलग कमेंट थ्रेड मिलता है।

#### Rich Content Editor Button

यदि **Editor Button** placement सक्षम है, तो इंस्ट्रक्टर Rich Content Editor का उपयोग करने वाली किसी भी सामग्री में FastComments जोड़ सकते हैं:

1. एक **Page**, **Quiz**, या **Announcement** एडिट करें।
2. Rich Content Editor टूलबार में, **FastComments** बटन पर क्लिक करें।
3. एक कमेंटिंग स्टाइल चुनें: **Comments**, **Collab Chat**, या **Collab Chat + Comments**। Collab Chat स्टाइल के लिए, रीडिंग को एक शीर्षक दें और उसका टेक्स्ट पेस्ट करें। देखें [Commenting Styles](#canvas-lms-commenting-styles)।
4. **Add** पर क्लिक करें। FastComments सामग्री में एम्बेड हो जाता है।
5. पेज सेव करें।

जब छात्र पेज देखते हैं, तो एम्बेडेड FastComments उस पेज के लिए अद्वितीय थ्रेड के साथ लोड होता है।

#### Modules

इंस्ट्रक्टर FastComments को एक module item के रूप में भी जोड़ सकते हैं, जो Collab Chat रीडिंग असाइन करने का सामान्य तरीका है:

1. कोर्स का **Modules** पेज खोलें।
2. किसी मॉड्यूल में आइटम जोड़ने के लिए **+** पर क्लिक करें, और **External Tool** चुनें।
3. सूची में **FastComments** पर क्लिक करें।
4. एक कमेंटिंग स्टाइल चुनें, और Collab Chat के लिए रीडिंग को एक शीर्षक दें और उसका टेक्स्ट पेस्ट करें। **Add** पर क्लिक करें।
5. **Add Item** पर क्लिक करें। जब आप चाहें कि छात्र इसे देखें, तो आइटम प्रकाशित करें।

Canvas रीडिंग के शीर्षक से module item का पेज शीर्षक दिखाता है। छात्र आइटम खोलते हैं और रीडिंग देखते हैं, जिसके साथ Collab Chat जुड़ा होता है।

**FastComments External Tool के अंतर्गत सूचीबद्ध नहीं है?** Module item placement दिसंबर 2026 में जोड़ा गया था। Canvas Developer Key सेव होने पर टूल के placements पढ़ता है, इसलिए उससे पहले बनाई गई keys केवल Assignment View और Editor Button placements ही प्रदान करती हैं। एक Canvas एडमिन इसे **Admin > Developer Keys** खोलकर, FastComments key को एडिट करके, और इसे दोबारा सेव करके जोड़ सकता है ताकि Canvas आपके Configuration URL से कॉन्फ़िगरेशन फिर से लोड करे। यदि FastComments उससे पहले Dynamic Registration के माध्यम से इंस्टॉल किया गया था, तो <a href="https://fastcomments.com/auth/my-account/help" target="_blank">हमसे संपर्क करें</a> और हम placement जोड़ने में आपकी मदद करेंगे। तब तक Editor Button पहले से ही हर कमेंटिंग स्टाइल प्रदान करता है।

#### Automatic SSO

हर placement में, छात्र अपने Canvas खाते के माध्यम से स्वचालित रूप से साइन इन हो जाते हैं। नाम, ईमेल, और अवतार LTI लॉन्च के माध्यम से सिंक होते हैं, किसी अलग लॉगिन की आवश्यकता नहीं होती।

#### Lock Down Public Access (अनुशंसित)

डिफ़ॉल्ट रूप से, FastComments कमेंट डेटा सार्वजनिक रूप से पढ़ने योग्य है। जो कोई भी थ्रेड का URL या API endpoint अनुमान लगा सकता है, वह Canvas के बाहर भी उसके कमेंट्स देख सकता है। कोर्स चर्चाओं के लिए आप लगभग निश्चित रूप से देखने को केवल नामांकित छात्रों तक सीमित करना चाहेंगे।

अपना <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization पेज</a> खोलें और **Require SSO To View Comments** सक्षम करके एक नियम बनाएं, फिर सुरक्षा स्तर को **Secure SSO** पर सेट करें ताकि थ्रेड्स केवल साइन किए गए LTI लॉन्च के माध्यम से ही लोड किए जा सकें।

पूरी जानकारी के लिए, जिसमें नियम को एक डोमेन या पेज तक सीमित करने का तरीका शामिल है, देखें [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments)।