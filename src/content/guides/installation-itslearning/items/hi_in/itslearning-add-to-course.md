itslearning ऐप्स किसी कोर्स के **Add** मेनू का विस्तार करते हैं, और ऐप से बनाए गए संसाधनों को किसी प्लान में जोड़ा जा सकता है।

#### किसी प्लान में FastComments जोड़ें

1. कोर्स खोलें और प्लान के शीर्षक पर क्लिक करें। यदि प्लान कोर्स के फ्रंट पेज पर नहीं है, तो इसे **Plans** टैब के अंतर्गत खोजें।
2. **Resources and activities** सेक्शन में, **Add** पर क्लिक करें।
3. आपके लिए उपलब्ध हर संसाधन प्रकार की सूची देखने के लिए **Show all** पर क्लिक करें।
4. **FastComments** चुनें।
5. प्लान की **Visibility** सेटिंग और संसाधन की सेटिंग्स में, **Visible for students** चालू करें।

कोर्स के **Resources** टैब से जोड़े गए संसाधन, प्लान के बजाय, किसी प्लान में नहीं जोड़े जाते हैं।

#### थ्रेड पहचान

प्रत्येक FastComments संसाधन की अपनी कमेंट थ्रेड होती है, जो LTI resource link ID पर आधारित होती है।
#### सार्वजनिक एक्सेस प्रतिबंधित करें (अनुशंसित)

डिफ़ॉल्ट रूप से, FastComments कमेंट डेटा सार्वजनिक रूप से पढ़ने योग्य होता है। जो कोई भी किसी थ्रेड का URL या API endpoint अनुमान लगा सकता है, वह उसके कमेंट देख सकता है, यहां तक कि itslearning के बाहर भी। कोर्स चर्चाओं के लिए, देखने की अनुमति केवल उन उपयोगकर्ताओं तक सीमित करें जो itslearning से FastComments लॉन्च करते हैं।

अपना <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> खोलें और **Require SSO To View Comments** सक्षम करके एक नियम बनाएं, फिर सुरक्षा स्तर को **Secure SSO** पर सेट करें ताकि थ्रेड केवल हस्ताक्षरित LTI लॉन्च के माध्यम से ही लोड किए जा सकें।

पूरी प्रक्रिया के लिए, जिसमें नियम को किसी एक डोमेन या पेज तक सीमित करने का तरीका भी शामिल है, [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) देखें।