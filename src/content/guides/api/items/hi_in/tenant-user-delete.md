[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

यह रूट id द्वारा एक `TenantUser` को हटाने की सुविधा प्रदान करता है।

`deleteComments` क्वेरी पैरामीटर के माध्यम से यूज़र की कमेंट्स को डिलीट करना संभव है। ध्यान दें कि यदि यह true है:

1. यूज़र की सभी कमेंट्स लाइव डिलीट हो जाएंगी।
2. सभी __child__ (अब orphan) कमेंट्स प्रत्येक कमेंट से जुड़े पेज कॉन्फ़िगरेशन के आधार पर डिलीट या anonymize कर दिए जाएंगे। उदाहरण के लिए यदि thread deletion mode "anonymize" है, तो replies बने रहेंगे, और यूज़र की कमेंट्स anonymize कर दी जाएंगी। यह केवल तब लागू होता है जब `commentDeleteMode` `Remove` हो (डिफ़ॉल्ट मान)।
3. `creditsCost` `10` हो जाता है।

### Anonymized Comments

आप यूज़र की कमेंट्स को बनाए रख सकते हैं लेकिन `commentDeleteMode=1` सेट करके उन्हें केवल anonymize कर सकते हैं।

यदि यूज़र की कमेंट्स anonymize कर दी जाती हैं तो निम्नलिखित मान null सेट कर दिए जाते हैं:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` और `isDeletedUser` को `true` सेट कर दिया जाता है।

रेंडरिंग के समय, कमेंट विजेट यूज़र के नाम के लिए `DELETED_USER_PLACEHOLDER` (डिफ़ॉल्ट: "[deleted]") और कमेंट के लिए `DELETED_CONTENT_PLACEHOLDER` का उपयोग करेगा। इन्हें Widget Customization UI के माध्यम से कस्टमाइज़ किया जा सकता है।

### उदाहरण

[inline-code-attrs-start title = 'TenantUser हटाने का cURL उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser हटाने का रिक्वेस्ट स्ट्रक्चर'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // डिफ़ॉल्ट
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** यूज़र की कमेंट्स को भी डिलीट करने के लिए आप इसे true सेट कर सकते हैं। इससे क्रेडिट लागत दोगुनी हो जाएगी। **/
    deleteComments?: 'true' | 'false'
    /** यूज़र की कमेंट्स को कैसे हैंडल करना है यह तय करने के लिए आप इसे अपनी इच्छानुसार सेट कर सकते हैं। **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'TenantUser हटाने का रिस्पॉन्स स्ट्रक्चर'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** विफलता पर शामिल। **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** विफलता पर शामिल। **/
    reason?: string
}
[inline-code-end]