[api-resource-header-start name = 'QuestionResultsAggregate'; route = 'GET /api/v1/question-results-aggregate'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Ovdje se provodi agregacija rezultata.

Struktura odgovora agregacije je sljedeća:

[inline-code-attrs-start title = 'Struktura QuestionResultsAggregationResult'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
    /** Ukupan broj agregiranih rezultata. **/
    total: number
    /** Rezultirajući težinski prosjek. To je decimalni broj, obično s dva ili manje decimale. **/
    average: number
    /** Datumski niz koji predstavlja kada su ti podaci izračunati, budući da mogu doći iz predmemorije. **/
    createdAt: string
}
[inline-code-end]

Evo parametara upita dostupnih za agregaciju:

[inline-code-attrs-start title = 'Struktura QuestionResultsAggregation zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Možete agregirati rezultate za jedno ili više pitanja. **/
    questionId: string | string[]
    startDate?: string | number
    timeBucket?: 'day' | 'month' | 'year'
    /** Agregacija za određenu stranicu. **/
    urlId?: string
    /** Agregacija za određenog korisnika. **/
    userId?: string
    /** Forsiraj ponovni izračun sada i ažuriraj predmemoriju. **/
    forceRecalculate?: boolean
}
[inline-code-end]

Evo primjera zahtjeva:

[inline-code-attrs-start title = 'Primjer QuestionResultsAggregation'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id'
[inline-code-end]

Primjer odgovora:

[inline-code-attrs-start title = 'Primjer odgovora QuestionResultsAggregation'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora QuestionResultsAggregation'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregationResponse {
    status: 'success' | 'failed'
    /** Uključeno u slučaju neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Uključeno u slučaju neuspjeha. **/
    reason?: string
    data: QuestionResultsAggregationResult
}
[inline-code-end]

### Napomene o performansama

- U slučaju promašaja predmemorije, agregacije općenito traju pet sekundi po milijunu rezultata.
- Inače, zahtjevi su konstantnog vremena izvršavanja.

### Napomene o predmemoriji i trošku

- Kada je naveden `forceRecalculate`, trošak je uvijek `10`, umjesto uobičajenih `2`.
- Ako predmemorija istekne i podaci se ponovno izračunaju, trošak je i dalje konstantnih `2` ako `forceRecalculate` nije naveden. Predmemorija istječe na temelju veličine agregiranog skupa podataka (može varirati između 30 sekundi i 5 minuta).
- To je kako bi se potaknulo korištenje predmemorije.