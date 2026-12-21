[api-resource-header-start name = 'QuestionResultsAggregate'; route = 'GET /api/v1/question-results-aggregate'; creditsCost = 2; creditsVary = true; api-resource-header-end]

Sonuçların toplandığı (agregasyon) yer burasıdır.

Agregasyon yanıt yapısı aşağıdaki gibidir:

[inline-code-attrs-start title = 'QuestionResultsAggregationResult Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultDataPoint {
    /** Geçerli veri noktası (tarih kovası veya sayfa) için o değerin gerçekleşme sayısının değere karşılık gelen haritası. **/
    v: Map<ValueAsString, number>
    total: number
}

interface QuestionResultsAggregationResult {
    /** Not - timeBucket belirtilmediğinde null olur. **/
    dataByDateBucket?: Map<DateString, QuestionResultDataPoint>
    dataByUrlId?: Map<URLIdString, QuestionResultDataPoint>
    countsByValue?: Map<ValueAsString, number>
    /** Agregasyonu yapılan toplam sonuç sayısı. **/
    total: number
    /** Elde edilen ağırlıklı ortalama. Float tipindedir, genellikle iki ondalık basamak veya daha az. **/
    average: number
    /** Bu verinin ne zaman hesaplandığını gösteren tarih dizgesi, çünkü önbellekten gelmiş olabilir. **/
    createdAt: string
}
[inline-code-end]

Agregasyon için kullanılabilir sorgu parametreleri şunlardır:

[inline-code-attrs-start title = 'QuestionResultsAggregation İstek Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Bir veya daha fazla soru için sonuçları agregasyon yapabilirsiniz. **/
    questionId: string | string[]
    startDate?: string | number
    timeBucket?: 'day' | 'month' | 'year'
    /** Belirli bir sayfa için agregasyon yapar. **/
    urlId?: string
    /** Belirli bir kullanıcı için agregasyon yapar. **/
    userId?: string
    /** Şimdi yeniden hesaplamaya zorlar ve önbelleği günceller. **/
    forceRecalculate?: boolean
}
[inline-code-end]

İşte örnek bir istek:

[inline-code-attrs-start title = 'QuestionResultsAggregation Örneği'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id'
[inline-code-end]

Örnek yanıt:

[inline-code-attrs-start title = 'QuestionResultsAggregation Yanıt Örneği'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'QuestionResultsAggregation Yanıt Yapısı'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregationResponse {
    status: 'success' | 'failed'
    /** Başarısızlık durumunda dahil edilir. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Başarısızlık durumunda dahil edilir. **/
    reason?: string
    data: QuestionResultsAggregationResult
}
[inline-code-end]

### Performans Notları

- Önbellek ıska durumunda agregasyonlar genellikle milyon sonuç başına beş saniye sürer.
- Aksi takdirde, istekler sabit zamanlıdır.

### Önbellekleme ve Maliyet Notları

- `forceRecalculate` belirtildiğinde maliyet her zaman normal `2` yerine `10` olur.
- Önbellek süresi dolarsa ve veri yeniden hesaplanırsa, `forceRecalculate` belirtilmediği takdirde maliyet yine sabit `2` olur. Önbellek, agregasyonu yapılan veri seti boyutuna göre süresi dolabilir (30 saniye ile 5 dakika arasında değişebilir).
- Bu, önbelleğin kullanımını teşvik etmek içindir.