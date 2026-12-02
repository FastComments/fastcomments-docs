Pantheon पर, कोड केवल Dev environment (और Multidev environments) पर ही जोड़ा या बदला जा सकता है। Test और Live को कोड deploys के माध्यम से मिलता है, और उनका कोड read-only होता है। WordPress dashboard से plugin इंस्टॉल करना केवल SFTP connection mode में Dev पर काम करता है। यदि WordPress FTP credentials मांगे, तो environment या connection mode गलत है।

#### Dev पर इंस्टॉल करें

1. Pantheon Site Dashboard में, `Dev` टैब खोलें, `Code` चुनें, और connection mode को `SFTP` पर सेट करें।
2. Dev का WordPress dashboard खोलने के लिए `Site Admin` पर क्लिक करें।
3. `Plugins > Add New` में जाएं, `FastComments` खोजें, और `Install Now` पर क्लिक करें।
4. Site Dashboard पर वापस जाएं, pending changes की समीक्षा करें, एक commit message दर्ज करें, और `Commit` पर क्लिक करें।

Plugin [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) से भी उपलब्ध है। Pantheon के `wordpress-composer-managed` upstream पर आधारित साइटें plugins Composer से जोड़ती हैं, साइट के `composer.json` में कॉन्फ़िगर किए गए WordPress.org mirror (WPackagist या WP Packages) से।

#### Test और Live पर Deploy करें

1. `Test` टैब खोलें, `Deploys` चुनें, और `Deploy Code from Development to Test Environment` पर क्लिक करें।
2. `Live` टैब खोलें, `Deploys` चुनें, और `Deploy Code from Test to Live Environment` पर क्लिक करें।

Plugin activation database में संग्रहीत होती है, और प्रत्येक environment की अपनी database होती है। जिस environment पर आप FastComments चाहते हैं, वहां के WordPress dashboard के `Plugins` से plugin को activate करें।

Terminus के साथ वही चरण:

[inline-code-attrs-start title = 'Terminus के साथ इंस्टॉल और Deploy'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Live पर Setup चलाएं

Live साइट के WordPress left navigation में `FastComments` पर क्लिक करें और setup चरणों का पालन करें। Live database में साइट की वर्तमान comments होती हैं, इसलिए उन्हें FastComments पर अपलोड करने के लिए वहां setup चलाएं। Setup [WordPress guide](/guide-installation-wordpress.html) में वर्णित है।

#### Network आवश्यकताएं

Plugin द्वारा किए गए सभी requests Pantheon से `fastcomments.com` की ओर outbound HTTPS requests हैं, या EU accounts के लिए `eu.fastcomments.com` की ओर। Plugin के `/wp-json/fastcomments/v1/api/` के अंतर्गत REST routes plugin के admin pages द्वारा उपयोग किए जाते हैं और administrator की आवश्यकता होती है।