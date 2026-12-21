[api-resource-header-start name = 'QuestionResultsAggregate'; route = 'GET /api/v1/question-results-aggregate'; creditsCost = 2; creditsVary = true; api-resource-header-end]

ここでは結果の集計が行われます。

集計レスポンスの構造は以下の通りです:

[inline-code-attrs-start title = 'QuestionResultsAggregationResult 構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultDataPoint {
    /** 現在のデータポイント(日付バケットまたはページ)における値ごとの出現回数のマップ。 **/
    v: Map<ValueAsString, number>
    total: number
}

interface QuestionResultsAggregationResult {
    /** 注意 - timeBucket が指定されていない場合は null になります。 **/
    dataByDateBucket?: Map<DateString, QuestionResultDataPoint>
    dataByUrlId?: Map<URLIdString, QuestionResultDataPoint>
    countsByValue?: Map<ValueAsString, number>
    /** 集計された結果の総数。 **/
    total: number
    /** 結果の加重平均。浮動小数点数で、通常は小数点以下2桁以下です。 **/
    average: number
    /** このデータがいつ計算されたかを表す日付文字列。キャッシュから取得される可能性があるためです。 **/
    createdAt: string
}
[inline-code-end]

集計に使用できるクエリパラメータは以下の通りです:

[inline-code-attrs-start title = 'QuestionResultsAggregation リクエスト構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** 1つまたは複数の質問の結果を集計できます。 **/
    questionId: string | string[]
    startDate?: string | number
    timeBucket?: 'day' | 'month' | 'year'
    /** 特定のページの集計。 **/
    urlId?: string
    /** 特定のユーザーの集計。 **/
    userId?: string
    /** 今すぐ強制的に再計算し、キャッシュを更新します。 **/
    forceRecalculate?: boolean
}
[inline-code-end]

リクエストの例:

[inline-code-attrs-start title = 'QuestionResultsAggregation の例'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id'
[inline-code-end]

レスポンスの例:

[inline-code-attrs-start title = 'QuestionResultsAggregation レスポンス例'; type = 'json'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'QuestionResultsAggregation レスポンス構造'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregationResponse {
    status: 'success' | 'failed'
    /** 失敗時に含まれます。 **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** 失敗時に含まれます。 **/
    reason?: string
    data: QuestionResultsAggregationResult
}
[inline-code-end]

### パフォーマンスに関する注意

- キャッシュミスの場合、集計には通常100万件の結果あたり約5秒かかります。
- それ以外の場合、リクエストは一定時間で処理されます。

### キャッシュとコストに関する注意

- `forceRecalculate` を指定した場合、コストは通常の `2` ではなく常に `10` になります。
- キャッシュが失効してデータが再計算された場合でも、`forceRecalculate` を指定していなければコストは一定の `2` のままです。キャッシュは集計されたデータセットのサイズに基づいて失効します(30秒から5分の間で変動します)。
- これはキャッシュの利用を促進するためのものです。