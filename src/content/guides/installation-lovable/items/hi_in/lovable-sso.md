यदि विज़िटर आपके Lovable ऐप में साइन इन करते हैं, तो Secure SSO उन्हें अपने ऐप खाते के साथ टिप्पणी करने की सुविधा देता है। इसके बाद `CommentWidget` एलिमेंट को एक `sso` prop भी प्राप्त होता है जिसमें उपयोगकर्ता के बारे में साइन किया गया डेटा होता है। इसका फ़ॉर्मैट [Secure SSO दस्तावेज़ीकरण](/guide-customizations-and-configuration.html#sso-secure) में वर्णित है।

सिग्नेचर एक HMAC-SHA256 हैश होता है जो आपके [FastComments API secret](https://fastcomments.com/auth/my-account/api-secret) से बनाया जाता है। इसे सर्वर कोड में बनाया जाना चाहिए:

- नए Lovable ऐप्स, जो TanStack Start का उपयोग करते हैं, सर्वर कोड को ऐप में सर्वर फ़ंक्शन के रूप में चलाते हैं।
- पुराने React और Vite ऐप्स सर्वर कोड को एज फ़ंक्शन के रूप में चलाते हैं।

API secret को किसी कंपोनेंट में, ब्राउज़र में चलने वाले किसी अन्य कोड में, या प्रोजेक्ट चैट में किसी संदेश में न रखें। इसे Lovable में `More` → `Secrets` के अंतर्गत जोड़ें। इसे किसी ऐसे वेरिएबल में स्टोर न करें जो `VITE_` से शुरू होता है, क्योंकि Lovable उन मानों को ब्राउज़र कोड में शामिल करता है।

`FASTCOMMENTS_API_SECRET` नाम से secret जोड़ने के बाद, प्रोजेक्ट चैट में इस सुविधा का वर्णन करें:

[inline-code-attrs-start title = 'Secure SSO के लिए प्रॉम्प्ट'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Add FastComments Secure SSO to the Comments component. Follow https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Create the SSO data in server code, for the user who is signed in on the server. Read the API secret from the project secret FASTCOMMENTS_API_SECRET. Return only userDataJSONBase64, verificationHash and timestamp to the browser. Never return the API secret.

Do not accept a user ID, email or name from the browser. Read them from the session on the server.

Pass the returned values to the comment widget in the sso prop. Create new SSO data each time the page is loaded, and do not store it.
[inline-code-end]

प्रकाशित करने से पहले जेनरेट किए गए कोड की समीक्षा करें। API secret केवल सर्वर कोड में पढ़ा जाना चाहिए, और उपयोगकर्ता सर्वर-साइड सेशन से आना चाहिए। ब्राउज़र द्वारा भेजे गए उपयोगकर्ता विवरणों पर सिग्न करने वाला फ़ंक्शन किसी विज़िटर को दूसरे उपयोगकर्ता के रूप में टिप्पणी करने की अनुमति दे देगा।