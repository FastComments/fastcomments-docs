FastComments मॉड्यूल [drupal.org/project/fcom](https://www.drupal.org/project/fcom) पर प्रकाशित है। यह Drupal 10 और 11 को सपोर्ट करता है और PHP 8.1 या नया संस्करण आवश्यक है। Composer पैकेज `drupal/fcom` है और मॉड्यूल का मशीन नाम `fastcomments` है। यह केवल कोर `user` और `field` मॉड्यूल पर निर्भर करता है।

#### Integrated Composer के साथ मॉड्यूल जोड़ें

Pantheon के `drupal-composer-managed` upstream पर Drupal साइटें Integrated Composer का उपयोग करती हैं। Pantheon कोड पुश होने पर कमिट किए गए `composer.lock` का उपयोग करके `composer install` चलाता है, इसलिए केवल `composer.json` और `composer.lock` कमिट किए जाते हैं। Drupal एडमिन इंटरफ़ेस से मॉड्यूल इंस्टॉल करने से `composer.json` अपडेट नहीं होता, और उस तरह जोड़े गए मॉड्यूल अगली बिल्ड में हटा दिए जाते हैं।

1. Pantheon Site Dashboard में, `Dev` टैब खोलें, `Code` चुनें, और कनेक्शन मोड `Git` पर सेट करें।
2. `Clone with Git` पर क्लिक करें और टर्मिनल में क्लोन कमांड चलाएँ।
3. क्लोन में, मॉड्यूल जोड़ें और बदलाव पुश करें:

[inline-code-attrs-start title = 'FastComments मॉड्यूल जोड़ें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
composer install
composer require drupal/fcom
git add composer.json composer.lock
git commit -m "Add FastComments module"
git push origin master
[inline-code-end]

Dev एनवायरनमेंट `master` ब्रांच को ट्रैक करता है। Pantheon Composer चलाता है और बदलाव Dev पर डिप्लॉय करता है।

#### Dev पर सक्षम और कॉन्फ़िगर करें

Terminus के साथ, या Dev साइट पर `Extend` (`/admin/modules`) से मॉड्यूल सक्षम करें:

[inline-code-attrs-start title = 'Dev पर मॉड्यूल सक्षम करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus drush <site>.dev -- en fastcomments -y
[inline-code-end]

Tenant ID, API Secret, और SSO मोड `Administration > Configuration > Content > FastComments` (`/admin/config/content/fastcomments`) पर कॉन्फ़िगर करें, और कंटेंट टाइप्स में `FastComments` फ़ील्ड जोड़ें। ये चरण, और API Secret को डेटाबेस के बाहर संग्रहीत करने के विकल्प, [Drupal गाइड](/guide-installation-drupal.html) में वर्णित हैं।

#### Test और Live पर डिप्लॉय करें

1. `Test` टैब खोलें, `Deploys` चुनें, और `Deploy Code from Development to Test Environment` पर क्लिक करें।
2. `Live` टैब खोलें, `Deploys` चुनें, और `Deploy Code from Test to Live Environment` पर क्लिक करें।

डिप्लॉय केवल कोड को स्थानांतरित करता है। मॉड्यूल की स्थिति और मॉड्यूल कॉन्फ़िगरेशन प्रत्येक एनवायरनमेंट के डेटाबेस में संग्रहीत होते हैं। Test और Live पर मॉड्यूल सक्षम और कॉन्फ़िगर करें, या अपने कॉन्फ़िगरेशन मैनेजमेंट वर्कफ़्लो के साथ कॉन्फ़िगरेशन डिप्लॉय करें:

[inline-code-attrs-start title = 'Live पर मॉड्यूल सक्षम करें'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus drush <site>.live -- en fastcomments -y
[inline-code-end]

#### Cron

मॉड्यूल Drupal cron का उपयोग नहीं करता, इसलिए Pantheon का प्रति घंटे का cron इसे प्रभावित नहीं करता। विजेट पेज देखे जाने पर ब्राउज़र में FastComments से कमेंट लोड करता है।

#### Webhook URL

मॉड्यूल का सेटिंग्स पेज एक webhook URL (`/fastcomments/webhook`) दिखाता है, जिसे कमेंट नोटिफिकेशन ईमेल के लिए [FastComments webhooks पेज](https://fastcomments.com/auth/my-account/manage-data/webhooks) पर कॉन्फ़िगर करें। URL उस एनवायरनमेंट के डोमेन से बनता है जिस पर सेटिंग्स पेज खोला गया है। साइट के कस्टम डोमेन के साथ Live पर सेटिंग्स पेज खोलें, ताकि webhook `pantheonsite.io` डोमेन के बजाय Live की ओर इंगित हो।