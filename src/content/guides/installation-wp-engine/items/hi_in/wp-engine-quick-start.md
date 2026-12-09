1. WP Engine एनवायरनमेंट के WordPress एडमिन में, `Plugins > Add Plugin` पर जाएँ, `FastComments` खोजें, फिर प्लगइन इंस्टॉल और एक्टिवेट करें।
2. एडमिन मेन्यू में `FastComments` पर क्लिक करें और सेटअप पूरा करें।
3. साइट का डोमेन, और जिन एनवायरनमेंट पर आप टेस्ट करते हैं उनका `environmentname.wpenginepowered.com` डोमेन, [डोमेन कॉन्फ़िगरेशन पेज](https://fastcomments.com/auth/my-account/configure-domains) पर जोड़ें।
4. WordPress एडमिन में `WP Engine > Caching > Clear All Caches` से पेज कैश साफ़ करें ताकि कैश किए गए पेजों पर विजेट लोड हो।
5. [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) पेज पर चुनें कि कमेंट्स कैसे अप्रूव होंगी और स्पैम कैसे हैंडल होगा।
6. [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) पेज पर उन लोगों को जोड़ें जो कमेंट्स की समीक्षा करते हैं।
7. WP Engine User Portal में, एनवायरनमेंट के `Utilities` पेज पर `Alternate cron` चालू करें ताकि कमेंट सिंक शेड्यूल पर चले।