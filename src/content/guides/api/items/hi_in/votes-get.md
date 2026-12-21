[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

वोट्स को `urlId` द्वारा फ़ेच किया जाना चाहिए।

लागत लौटाए गए वोट्स की संख्या पर आधारित है, जो लौटाए गए प्रत्येक `1000 वोट्स पर 1 क्रेडिट` की दर से है, न्यूनतम `1` के साथ।

### वोट्स के प्रकार

तीन प्रकार के वोट्स होते हैं:

- प्रमाणित वोट्स (Authenticated Votes), जो संबंधित कमेंट पर लागू होते हैं। आप इन्हें इस API के माध्यम से बना सकते हैं।
- प्रमाणित वोट्स, जो सत्यापन के लिए **लंबित** हैं, और इस प्रकार अभी तक कमेंट पर लागू नहीं हुए हैं। ये तब बनते हैं जब कोई उपयोगकर्ता FastComments.com के *login to vote* तंत्र का उपयोग करता है।
- अनाम वोट्स (Anonymous Votes), जो संबंधित कमेंट पर लागू होते हैं। ये अनाम कमेंटिंग के साथ बनाए जाते हैं।

इन्हें भ्रम को कम करने के लिए API में अलग-अलग सूचियों में लौटाया जाता है।

[inline-code-attrs-start title = 'वोट्स cURL उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'वोट्स रिक्वेस्ट संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'वोट्स रिस्पॉन्स संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Anonymous votes, applied to their corresponding comments. **/
    appliedAnonymousVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### अनाम वोट्स संबंधी नोट्स

ध्यान दें कि इस API के माध्यम से बनाए गए अनाम वोट्स `appliedAuthorizedVotes` सूची में दिखाई देंगे। उन्हें प्रमाणित माना जाता है क्योंकि उन्हें API के माध्यम से API कुंजी के साथ बनाया गया था।

`appliedAnonymousVotes` संरचना उन वोट्स के लिए है जो बिना ईमेल, API कुंजी आदि के बनाए गए थे।