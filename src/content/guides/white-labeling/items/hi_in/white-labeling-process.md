White Labeling सेट अप करने की प्रक्रिया इस प्रकार है:

1. चुनें कि बिलिंग कैसे संभाली जाएगी।
   1. FastComments Pro, Plus या Business के साथ, आप एक निश्चित संख्या तक के white labeled tenants के लिए एक निश्चित राशि का भुगतान करते हैं। FastComments Unlimited के साथ, आप किसी भी संख्या के tenants के लिए एक निश्चित राशि का भुगतान करते हैं।
   2. FastComments Flex के साथ, आप प्रत्येक tenant और उस tenant के उपयोग के लिए भुगतान करते हैं।
   3. दोनों स्थितियों में आप प्रत्येक tenant की सीमाएँ सेट करते हैं।
      1. सीमाओं को प्रति-tenant आधार पर अनुकूलित किया जा सकता है। इसके अतिरिक्त, यदि आप बेचे जाने वाले packages को अपडेट करते हैं, तो आप मौजूदा ग्राहकों को पहले से दी गई pricing को बाधित किए बिना ऐसा कर सकते हैं।
2. FastComments.com की शब्दावली से परिचित हो जाएँ:
   1. `Tenant` एक "ग्राहक" है।
   2. `TenantUser` एक व्यवस्थापक है जिसे `Tenant` में विशेषाधिकारों का एक सेट प्राप्त होता है।
   3. `TenantPackage` एक package है जिसमें सीमाओं और pricing का एक सेट होता है जो एक `Tenant` के लिए उपलब्ध होता है।
3. Tenants को on-board करने के लिए हमारे [API](/guide-api.html) के साथ इंटीग्रेट करें या [scripts](https://github.com/FastComments/fastcomments-code-examples/tree/master/white-labeling) का उपयोग करें।