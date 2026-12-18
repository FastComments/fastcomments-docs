FastComments प्लेटफ़ॉर्म के साथ रजिस्टर होने के बाद, इंस्ट्रक्टर प्लेटफ़ॉर्म के मानक external tool फ़्लो का उपयोग करके इसे कोर्स कंटेंट में जोड़ते हैं। यह पेज Sakai 23.x और Schoology Enterprise को कवर करता है।

#### सार्वजनिक एक्सेस लॉक करें (अनुशंसित)

डिफ़ॉल्ट रूप से, FastComments का कमेंट डेटा दोनों प्लेटफ़ॉर्म पर सार्वजनिक रूप से पढ़ने योग्य होता है। जो कोई भी किसी थ्रेड का URL या API endpoint अनुमान लगा सकता है, वह Sakai या Schoology के बाहर भी उसके कमेंट देख सकता है। कोर्स चर्चाओं के लिए आप लगभग निश्चित रूप से देखने की अनुमति केवल नामांकित छात्रों तक सीमित करना चाहेंगे।

अपना <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">widget customization page</a> खोलें और **Require SSO To View Comments** सक्षम करके एक नियम बनाएं, फिर सुरक्षा स्तर को **Secure SSO** पर सेट करें ताकि थ्रेड केवल साइन किए गए LTI लॉन्च के माध्यम से ही लोड हो सकें।

पूरी प्रक्रिया के लिए [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) देखें, जिसमें नियम को किसी एक डोमेन या पेज तक सीमित करने का तरीका भी शामिल है।

#### Sakai

**1. किसी साइट में FastComments जोड़ें**

साइट maintainer प्रति-साइट आधार पर टूल सक्षम करता है:

1. साइट खोलें और बाएं नेविगेशन में **Site Info** पर क्लिक करें।
2. **Manage Tools** पर क्लिक करें।
3. **External Tools** सूची तक स्क्रॉल करें और **FastComments** को चालू करें।
4. **Continue** पर क्लिक करें, टूल सूची की समीक्षा करें, फिर **Finish** पर क्लिक करें।

अब FastComments साइट में एक left-nav आइटम के रूप में दिखाई देता है।

**2. Left-nav प्रविष्टि को पुनर्व्यवस्थित करें**

**Site Info** > **Tool Order** पर जाएं। **FastComments** को इच्छित स्थान पर खींचें और **Save** पर क्लिक करें। आप इस स्क्रीन से nav लेबल का नाम बदल भी सकते हैं और इसे छात्रों से छिपा भी सकते हैं।

**3. Lessons पेज में इनलाइन एम्बेड करें**

FastComments को standalone left-nav टूल के बजाय सीधे Lessons पेज के अंदर रखने के लिए:

1. साइट में **Lessons** टूल खोलें।
2. **Add Content** > **Add External Tool** पर क्लिक करें।
3. सूची से **FastComments** चुनें।
4. यदि FastComments ने पंजीकरण के दौरान Deep Linking का विज्ञापन किया था, तो Sakai FastComments की कमेंटिंग स्टाइल पिकर खोलता है: **Comments** रखें, या **Collab Chat** (या **Collab Chat + Comments**) चुनें और एक reading पेस्ट करें, फिर **Add** पर क्लिक करें। यदि Deep Linking का विज्ञापन नहीं किया गया था, तो Sakai कमेंट्स के साथ एक डिफ़ॉल्ट लॉन्च लिंक डालता है।
5. Lessons आइटम सेव करें।

प्रत्येक एम्बेडेड इंस्टेंस को उस resource link तक सीमित अपना अलग थ्रेड मिलता है।

**4. छात्र एक्सेस के लिए अनुमति समायोजन**

Sakai external tool लॉन्च को Realms के माध्यम से नियंत्रित करता है। यह पुष्टि करने के लिए कि छात्र FastComments लॉन्च कर सकते हैं:

1. Sakai एडमिन के रूप में साइन इन करें और **Administration Workspace** > **Realms** खोलें।
2. प्रासंगिक realm खोलें (उदाहरण के लिए, `!site.template.course` या विशिष्ट साइट realm)।
3. पुष्टि करें कि `access` रोल में `lti.launch` सक्षम है और **external.tools** समूह में रोल अनुमतियां दी गई हैं।
4. Realm सेव करें।

साइट-स्तरीय ओवरराइड के लिए, maintainer **Site Info** > **Tool Order** से प्रति-रोल टूल दृश्यता समायोजित कर सकता है, प्रति रोल FastComments को छिपाकर या दिखाकर।

**5. छात्र क्या देखते हैं**

छात्र FastComments left-nav आइटम पर क्लिक करते हैं (या एम्बेडेड Lessons ब्लॉक तक स्क्रॉल करते हैं) और सीधे थ्रेडेड कमेंट व्यू में पहुंच जाते हैं। SSO स्वचालित है: Sakai LTI लॉन्च में उपयोगकर्ता की पहचान भेजता है और FastComments उन्हें उनके Sakai खाते के तहत साइन इन करता है।

रोल मैपिंग:

- Sakai `Instructor` -> FastComments मॉडरेटर
- Sakai `Admin` (Administration Workspace में एडमिन) -> FastComments एडमिन
- Sakai `Student` / `access` -> FastComments कमेंटर

**6. Sakai से जुड़ी सावधानियां**

- **Manage Tools में टूल दिखाई नहीं देता।** यदि FastComments External Tools सूची में नहीं दिखता है, तो Sakai एडमिन को टूल रजिस्ट्री खोलनी होगी (**Administration Workspace** > **External Tools** > **FastComments**) और **Stealthed** को `false` सेट करना होगा। Stealthed टूल प्रति-साइट Manage Tools पिकर से छिपे होते हैं।
- साझा-सेशन ब्राउज़र में लॉन्च टूटना। Sakai का पोर्टल CSRF टोकन ब्राउज़र सेशन से बंधा होता है। यदि कोई छात्र अलग-अलग टैब में दो Sakai साइटों में साइन इन है या उसका सेशन पुराना है, तो लॉन्च 403 लौटाता है। समाधान: अन्य Sakai टैब बंद करें, साइन आउट करें, फिर से साइन इन करें, और दोबारा लॉन्च करें। एडमिन यदि यह पूरे क्लस्टर में हो रहा हो तो `sakai.csrf.token.cache.ttl` भी बढ़ा सकते हैं।
- **फ्रेम एम्बेडिंग।** पुष्टि करें कि `sakai.properties` में `lti.frameheight` पर्याप्त बड़ा है (600 या अधिक) ताकि कमेंट थ्रेड Lessons पेज के अंदर कटा न हो।

#### Schoology

Schoology Enterprise में दो इंस्टॉलेशन परिदृश्य हैं। कोर्स में टूल जोड़ने से पहले पुष्टि करें कि कौन सा लागू होता है।

**1. दो इंस्टॉलेशन परिदृश्य**

- **(a) Enterprise-स्तरीय इंस्टॉल।** Schoology System Administrator ने FastComments को संगठन स्तर पर इंस्टॉल किया और इसे सभी कोर्स या विशिष्ट कोर्स टेम्पलेट को सौंपा। इंस्ट्रक्टर इंस्टॉलेशन छोड़ देते हैं और सीधे "Add Materials" पर जाते हैं।
- **(b) इंस्ट्रक्टर स्व-इंस्टॉल।** इंस्ट्रक्टर **Course Options** > **External Tools** > **Install LTI Apps** से टूल को एक कोर्स में इंस्टॉल करता है। स्व-इंस्टॉल के लिए आवश्यक है कि System Administrator ने पहले org स्तर पर FastComments ऐप को अनुमोदित किया हो।

**2. FastComments को कोर्स सामग्री के रूप में जोड़ें**

कोर्स के अंदर:

1. कोर्स खोलें और **Materials** पर जाएं।
2. **Add Materials** > **Add File/Link/External Tool** पर क्लिक करें।
3. **External Tool** चुनें।
4. पंजीकृत टूल्स की सूची से **FastComments** चुनें।
5. एक **Name** सेट करें (यही छात्रों को materials सूची में दिखता है) और एक वैकल्पिक **Description**।
6. **Enable Grading** (grade passback) को **OFF** छोड़ दें। FastComments Schoology को ग्रेड वापस रिपोर्ट नहीं करता है, इसलिए grade passback सक्षम करने से एक खाली gradebook कॉलम बनता है।
7. **Submit** पर क्लिक करें।

सामग्री अब कोर्स materials सूची में दिखाई देती है और क्लिक करने पर FastComments थ्रेड खोलती है।

**3. Rich Text एडिटर के माध्यम से इनलाइन एम्बेडिंग**

यदि System Administrator ने पंजीकरण के दौरान FastComments के लिए Deep Linking placement सक्षम किया है, तो इंस्ट्रक्टर कमेंट थ्रेड को किसी भी Rich Text फ़ील्ड (assignment निर्देश, पेज बॉडी, चर्चा प्रॉम्प्ट) के अंदर एम्बेड कर सकते हैं:

1. लक्षित पेज पर Rich Text एडिटर खोलें।
2. टूलबार में **External Tool** (पहेली के टुकड़े) आइकन पर क्लिक करें।
3. **FastComments** चुनें।
4. FastComments की कमेंटिंग स्टाइल पिकर में, **Comments** रखें या कोई Collab Chat स्टाइल चुनें और एक reading पेस्ट करें, फिर **Add** पर क्लिक करें। [Commenting Styles](#lti-commenting-styles) देखें।
5. पेज सेव करें।

यदि External Tool बटन Rich Text एडिटर में नहीं दिखता है, तो इस टेनेंट पर इस टूल के लिए Deep Linking अक्षित है। नीचे दी गई सावधानियां देखें।

**4. दृश्यता और सेक्शन असाइनमेंट**

Schoology Course Options के माध्यम से प्रति-सेक्शन टूल उपलब्धता को सीमित करता है:

1. कोर्स से, **Course Options** > **External Tools** पर क्लिक करें।
2. प्रत्येक इंस्टॉल किए गए LTI ऐप के लिए, आप नियंत्रित करते हैं कि क्या यह कोर्स के सभी सेक्शन के लिए उपलब्ध है या विशिष्ट सेक्शन के लिए।
3. FastComments को कुछ सेक्शन तक सीमित करने के लिए, उन सेक्शन को अनचेक करें जिन्हें टूल नहीं दिखना चाहिए।
4. सेक्शन-स्तरीय एक्सेस यह भी नियंत्रित करता है कि कौन से सेक्शन FastComments के लिए **Add Materials** > **External Tool** प्रविष्टि देखते हैं।

**5. छात्र क्या देखते हैं**

छात्र FastComments सामग्री पर क्लिक करते हैं (या इनलाइन एम्बेड तक स्क्रॉल करते हैं) और थ्रेडेड चर्चा में पहुंच जाते हैं। SSO Schoology LTI लॉन्च के माध्यम से उनके Schoology खाते के तहत स्वचालित है।

रोल मैपिंग:

- Schoology `Administrator` -> FastComments एडमिन
- Schoology `Instructor` -> FastComments मॉडरेटर
- Schoology `Student` -> FastComments कमेंटर

**6. Schoology से जुड़ी सावधानियां**

- **केवल Enterprise।** व्यक्तिगत और मुफ्त Schoology खाते LTI 1.3 टूल्स इंस्टॉल नहीं कर सकते। यदि आपका टेनेंट मुफ्त टियर पर है, तो Course Options में **External Tools** विकल्प अनुपस्थित होता है। FastComments का उपयोग करने के लिए Schoology Enterprise में अपग्रेड करें।
- **टेनेंट डिफ़ॉल्ट द्वारा Deep Linking अक्षित।** कुछ Schoology टेनेंट org स्तर पर Deep Linking placement को प्रतिबंधित करते हैं। ऐसा होने पर, इंस्ट्रक्टर को केवल **Add Materials** > **External Tool** फ़्लो दिखता है और Rich Text एडिटर में External Tool बटन नहीं। इनलाइन एम्बेडिंग सक्षम करने के लिए, System Administrator **System Settings** > **Integration** > **LTI 1.3** > **FastComments** पर जाता है और **Content Item / Deep Linking** placement सक्षम करके सेव करता है।
- **प्रति-सेक्शन असाइनमेंट ओवरराइड।** यदि FastComments enterprise स्तर पर सौंपा गया है लेकिन इंस्ट्रक्टर इसे **Add Materials** में नहीं देख सकता, तो कोर्स का सेक्शन org-स्तरीय असाइनमेंट में शामिल नहीं है। System Administrator से FastComments ऐप असाइनमेंट में सेक्शन जोड़ने का अनुरोध करें।
- **सामग्री का नाम बनाम थ्रेड पहचान।** Schoology में सामग्री का नाम बदलने से कमेंट थ्रेड नहीं हिलता। थ्रेड LTI resource link ID पर आधारित होते हैं, इसलिए नाम बदलने पर वही थ्रेड रहता है; सामग्री को हटाकर फिर से बनाने से एक नया, खाली थ्रेड बनता है।