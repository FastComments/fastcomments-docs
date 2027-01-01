यह गाइड MkDocs के साथ बनाई गई डॉक्यूमेंटेशन साइट में FastComments लाइव कमेंटिंग विजेट जोड़ती है।

MkDocs में कोई कमेंट सिस्टम शामिल नहीं है। विजेट को `theme.custom_dir` सेटिंग के साथ जोड़ा जाता है, जो आपके प्रोजेक्ट के एक फ़ोल्डर से अलग-अलग थीम टेम्पलेट्स को ओवरराइड करती है। इंस्टॉल की गई थीम को संपादित नहीं किया जाता।

निर्देश `mkdocs.yml` में सेट की गई थीम पर निर्भर करते हैं:

- Material for MkDocs (`name: material`) के लिए, [Step 1: Configure the Overrides Folder](#mkdocs-material-step-1) से शुरू करें।
- MkDocs के साथ शामिल थीम्स (`name: mkdocs` और `name: readthedocs`) के लिए, [Add Comments to the mkdocs and readthedocs Themes](#mkdocs-built-in-themes) देखें।

Material for MkDocs के मेंटेनर्स ने घोषणा की है कि थीम 5 मई, 2027 को अपने जीवनकाल के अंत तक पहुँच जाएगी ([Upcoming changes](https://zensical.org/upcoming-changes/#material-for-mkdocs))। इस गाइड के चरण संस्करण 9 पर लागू होते हैं।

इस गाइड के लिए FastComments खाते की आवश्यकता है। [आप यहाँ खाता बना सकते हैं।](https://fastcomments.com/auth/tenant-signup?packageId=flex)