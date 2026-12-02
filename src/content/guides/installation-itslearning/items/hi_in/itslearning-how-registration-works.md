itslearning को 1EdTech द्वारा LTI Advantage Complete प्लेटफ़ॉर्म के रूप में प्रमाणित किया गया है। यह प्रमाणन LTI 1.3, Deep Linking 2.0, Names and Role Provisioning Services 2.0, और Assignment and Grade Services 2.0 को कवर करता है। [itslearning के लिए 1EdTech प्रमाणन सूची](https://site.imsglobal.org/certifications?query=itslearning) देखें।

itslearning LTI Dynamic Registration का दस्तावेज़ीकरण नहीं करता है, इसलिए FastComments के <a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">LTI 1.3 Configuration पेज</a> पर जेनरेट किया गया registration URL itslearning के लिए उपयोग नहीं होता है। कनेक्शन configuration values का आदान-प्रदान करके मैन्युअल रूप से सेट अप किया जाता है:

1. आप itslearning सपोर्ट से registration का अनुरोध करते हैं और उन्हें FastComments endpoints देते हैं।
2. itslearning एक Client ID, एक Deployment ID, और अपने platform endpoints लौटाता है।
3. FastComments सपोर्ट उन values को आपके FastComments खाते पर रजिस्टर करता है।
4. एक सिस्टम एडमिनिस्ट्रेटर **Administration** > **Manage apps** के अंतर्गत FastComments ऐप जोड़ता है।
5. शिक्षक course plans में FastComments जोड़ते हैं।

किसी course में प्रत्येक FastComments आइटम को अपनी अलग comment thread मिलती है, जो LTI resource link ID पर आधारित होती है।