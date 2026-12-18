FastComments Canvas में LTI 1.3 Dynamic Registration को भी सपोर्ट करता है। Developer Key बनाने और Client ID को मैन्युअल रूप से कॉपी करने के बजाय, Canvas आपके लिए FastComments को रजिस्टर कर देता है, और एक रजिस्ट्रेशन कोड इसे आपके FastComments खाते से जोड़ देता है।

#### रजिस्ट्रेशन कोड प्राप्त करें

1. <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">अपने FastComments LTI 1.3 Configuration पेज</a> पर जाएँ।
2. **Platform** को **Auto-detect** पर ही छोड़ें और **Generate URL** पर क्लिक करें।
3. जो URL दिखाई दे, उसे सुरक्षित रखें। कोड उसका अंतिम भाग होता है। यह जनरेट करने के 30 मिनट बाद समाप्त हो जाता है और केवल एक बार काम करता है।

#### Canvas में FastComments रजिस्टर करें

1. Canvas में एडमिनिस्ट्रेटर के रूप में लॉग इन करें और **Admin** > अपना खाता > **Apps** > **Manage** पर जाएँ।
2. **Install a New App** पर क्लिक करें, **Dynamic Registration** चुनें, और यह **Dynamic Registration URL** दर्ज करें:

   ```
   https://fastcomments.com/lti/v1p3/register
   ```

3. Canvas एक FastComments स्क्रीन खोलता है जो रजिस्ट्रेशन कोड माँगता है। पिछले चरण का URL (या केवल उसके अंत में दिया कोड) पेस्ट करें और **Connect** पर क्लिक करें।
4. Canvas में ऐप की समीक्षा करें और इंस्टॉल पूरा करें। FastComments **Assignment View**, **Rich Content Editor** और **Link Selection** (module item) प्लेसमेंट तथा **Public** प्राइवेसी लेवल का अनुरोध करता है, ताकि छात्रों और शिक्षकों को साइन इन कराने के लिए नाम, ईमेल और अवतार का उपयोग किया जा सके।

नई कॉन्फ़िगरेशन <a href="https://fastcomments.com/auth/my-account/canvas-lti-config" target="_blank">आपके FastComments Canvas LTI पेज</a> पर दिखाई देगी, और लॉन्च Developer Key से बनाई गई कॉन्फ़िगरेशन की तरह ही काम करते हैं। [Add to a Course](#canvas-lms-add-to-course) के साथ जारी रखें।

यदि कोड स्क्रीन कहती है कि कोड नहीं मिला, तो या तो वह समाप्त हो गया है या पहले ही उपयोग किया जा चुका है। एक नया URL जनरेट करें और फिर से प्रयास करें।