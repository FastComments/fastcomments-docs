जो LTI 1.3 टूल पहले से itslearning App लाइब्रेरी में मौजूद नहीं है, उसे itslearning द्वारा पंजीकृत किया जाना आवश्यक है। itslearning का डेवलपर दस्तावेज़ीकरण दो रास्तों का वर्णन करता है:

- App लाइब्रेरी पंजीकरण। जब कोई साझा ग्राहक अनुरोध करता है, तो itslearning एक टूल को अपनी वैश्विक App लाइब्रेरी में जोड़ता है। यह अनुरोध आपके स्थानीय itslearning कार्यालय से जाता है।
- केवल-साइट पंजीकरण। केवल अपनी साइट के लिए अपना ऐप पंजीकृत करने की क्षमता आपके स्थानीय itslearning समर्थन द्वारा सक्षम की जा सकती है।

अपने itslearning समर्थन संपर्क से संपर्क करें, FastComments के लिए इनमें से कोई एक रास्ता अनुरोधित करें, और नीचे दिए गए मान प्रदान करें।

#### FastComments टूल कॉन्फ़िगरेशन

itslearning टूल प्रदाता से इन मानों का अनुरोध करता है:

| itslearning फ़ील्ड | FastComments मान |
|---|---|
| Login URI | `https://fastcomments.com/lti/v1p3/login` |
| Redirection URI | `https://fastcomments.com/lti/v1p3/launch` |
| Target Link URI | `https://fastcomments.com/lti/v1p3/launch` |
| Public key (JWK Set URI) | `https://fastcomments.com/lti/v1p3/jwks` |

#### गोपनीयता स्तर

किसी टूल के लिए itslearning का गोपनीयता स्तर डिफ़ॉल्ट रूप से Anonymous होता है। ऐसा गोपनीयता स्तर अनुरोधित करें जो उपयोगकर्ता का नाम और ईमेल भेजे। FastComments नाम को टिप्पणीकार के प्रदर्शन नाम के रूप में और ईमेल को सूचनाओं के लिए उपयोग करता है। जब कोई नाम नहीं भेजा जाता, तो टिप्पणीकार "LMS User" के रूप में दिखाए जाते हैं।

#### Deployment ID

itslearning प्रत्येक ग्राहक साइट के लिए एक Deployment ID जनरेट कर सकता है या टूल के लिए एक वैश्विक Deployment ID का उपयोग कर सकता है। अपनी साइट के लिए एक Deployment ID का अनुरोध करें।

#### itslearning द्वारा लौटाए जाने वाले मान

पंजीकरण के बाद, itslearning प्रदान करता है:

- Client ID
- Issuer
- Authentication URL
- OAuth2 Access Token URL
- Public JWK Set URL
- Deployment ID

इन्हें अगले चरण के लिए सुरक्षित रखें।