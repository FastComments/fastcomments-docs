[api-resource-header-start name = 'QuestionResultsAggregate'; route = 'GET /api/v1/question-results-aggregate'; creditsCost = 2; creditsVary = true; api-resource-header-end]

यहीं पर परिणामों का समुच्चयन (aggregation) होता है।

समुच्चयन प्रतिक्रिया की संरचना इस प्रकार है:

[inline-code-attrs-start title = 'QuestionResultsAggregationResult संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultDataPoint {
    /** A map of value to count of occurrences of that value for the current data point (date bucket or page). **/
    v: Map<ValueAsString, number>
    total: number
}

interface QuestionResultsAggregationResult {
    /** Note - is null when timeBucket not specified. **/
    dataByDateBucket?: Map<DateString, QuestionResultDataPoint>
    dataByUrlId?: Map<URLIdString, QuestionResultDataPoint>
    countsByValue?: Map<ValueAsString, number>
    /** The total number of results aggregated. **/
    total: number
    /** The resulting weighted average. It is a float, usually two decimals or fewer. **/
    average: number
    /** A date string representing when this data was calculated, since it might come from cache. **/
    createdAt: string
}
[inline-code-end]

समुच्चयन के लिए उपलब्ध क्वेरी पैरामीटर यहाँ दिए गए हैं:

[inline-code-attrs-start title = 'QuestionResultsAggregation रिक्वेस्ट संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** You can aggregate results for one or more questions. **/
    questionId: string | string[]
    startDate?: string | number
    timeBucket?: 'day' | 'month' | 'year'
    /** Aggregate for a specific page. **/
    urlId?: string
    /** Aggregate for a specific user. **/
    userId?: string
    /** Force recalculate now and update the cache. **/
    forceRecalculate?: boolean
}
[inline-code-end]

एक उदाहरण रिक्वेस्ट यहाँ है:

[inline-code-attrs-start title = 'QuestionResultsAggregation उदाहरण'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id'
[inline-code-end]

उदाहरण प्रतिक्रिया:

[inline-code-attrs-start title = 'QuestionResultsAggregation प्रतिक्रिया उदाहरण'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
    {
        "average": 8.33,
        "countsByValue": {
            "5": 1,
            "10": 2
        },
        "createdAt": "2023-08-30T00:00:00.000Z",
        "dataByUrlId": {
            "some-page": {
                "total": 3,
                "v": {
                    "5": 1,
                    "10": 2
                }
            }
        },
        "total": 3
    }
[inline-code-end]

[inline-code-attrs-start title = 'QuestionResultsAggregation प्रतिक्रिया संरचना'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregationResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Included on failure. **/
    reason?: string
    data: QuestionResultsAggregationResult
}
[inline-code-end]

### परफ़ॉर्मेंस नोट्स

- कैश मिस की स्थिति में, समुच्चयन में आमतौर पर प्रति मिलियन परिणाम पाँच सेकंड लगते हैं।
- अन्यथा, रिक्वेस्ट स्थिर समय (constant-time) में पूरी होती हैं।

### कैशिंग और लागत नोट्स

- जब `forceRecalculate` निर्दिष्ट किया जाता है, तो लागत सामान्य `2` के बजाय हमेशा `10` होती है।
- यदि कैश समाप्त हो जाता है और डेटा पुनर्गणना (recalculate) की जाती है, तो भी लागत स्थिर `2` रहती है जब तक `forceRecalculate` निर्दिष्ट नहीं किया जाता। कैश समुच्चित किए गए डेटा सेट के आकार के आधार पर समाप्त होता है (30 सेकंड से 5 मिनट के बीच भिन्न हो सकता है)।
- यह कैश के उपयोग को प्रोत्साहित करने के लिए है।