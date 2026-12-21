[api-resource-header-start name = 'QuestionConfig'; route = 'GET /api/v1/question-configs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

यह रूट एक बार में पृष्ठबद्ध (paginated) रूप से 1000 `QuestionConfig` ऑब्जेक्ट तक लौटाता है। लागत प्रत्येक 100 ऑब्जेक्ट पर 1 क्रेडिट है। इन्हें प्रश्न टेक्स्ट के आरोही क्रम (`question` फ़ील्ड) में सॉर्ट किया जाता है।

[inline-code-attrs-start title = 'QuestionConfig उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-configs?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'QuestionConfig रिक्वेस्ट संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigRequestByIdQueryParams {
    tenantId: string
    API_KEY: string
    /** पेजिनेशन के लिए। 0 से शुरू होता है। **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'QuestionConfig रिस्पॉन्स संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionConfigByIdResponse {
    status: 'success' | 'failed'
    /** विफलता पर शामिल। **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** विफलता पर शामिल। **/
    reason?: string
    questionConfigs: QuestionConfig[]
}
[inline-code-end]