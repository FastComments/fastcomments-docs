[api-resource-header-start name = 'QuestionResultsAggregate'; route = 'GET /api/v1/question-results-aggregate'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Овде се врши агрегација резултата.

Структура одговора агрегације је следећа:

[inline-code-attrs-start title = 'Структура QuestionResultsAggregationResult'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultDataPoint {
    /** Мапа вредности на број појављивања те вредности за тренутну тачку података (датумски скуп или страница). **/
    v: Map<ValueAsString, number>
    total: number
}

interface QuestionResultsAggregationResult {
    /** Напомена - null је када timeBucket није наведен. **/
    dataByDateBucket?: Map<DateString, QuestionResultDataPoint>
    dataByUrlId?: Map<URLIdString, QuestionResultDataPoint>
    countsByValue?: Map<ValueAsString, number>
    /** Укупан број агрегираних резултата. **/
    total: number
    /** Резултујући пондерисани просек. То је децимални број, обично са два или мање децимале. **/
    average: number
    /** Датаумски стринг који представља када су ови подаци израчунати, пошто могу доћи из кеша. **/
    createdAt: string
}
[inline-code-end]

Ево параметара упита доступних за агрегацију:

[inline-code-attrs-start title = 'Структура захтева QuestionResultsAggregation'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Можете агрегирати резултате за једно или више питања. **/
    questionId: string | string[]
    startDate?: string | number
    timeBucket?: 'day' | 'month' | 'year'
    /** Агрегација за одређену страницу. **/
    urlId?: string
    /** Агрегација за одређеног корисника. **/
    userId?: string
    /** Присилно прерачунај одмах и ажурирај кеш. **/
    forceRecalculate?: boolean
}
[inline-code-end]

Ево примера захтева:

[inline-code-attrs-start title = 'Пример QuestionResultsAggregation'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id'
[inline-code-end]

Пример одговора:

[inline-code-attrs-start title = 'Пример одговора QuestionResultsAggregation'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Структура одговора QuestionResultsAggregation'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregationResponse {
    status: 'success' | 'failed'
    /** Укључено у случају неуспеха. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Укључено у случају неуспеха. **/
    reason?: string
    data: QuestionResultsAggregationResult
}
[inline-code-end]

### Напомене о перформансама

- У случају промашаја кеша, агрегације генерално трају пет секунди по милион резултата.
- У супротном, захтеви су константног времена.

### Напомене о кеширању и трошковима

- Када је наведен `forceRecalculate`, трошак је увек `10`, уместо уобичајених `2`.
- Ако кеш истекне и подаци се прерачунају, трошак је и даље константних `2` ако `forceRecalculate` није наведен. Кеш истиче на основу величине агрегираног скупа података (може да варира између 30 секунди и 5 минута).
- Ово је намењено подстицању коришћења кеша.