[api-resource-header-start name = 'QuestionResultsCombinedWithComments'; route = 'GET /api/v1/question-results-aggregate/combine/comments'; creditsCost = 2; creditsVary = true; api-resource-header-end]

כאן מתבצע שילוב של תוצאות עם תגובות. שימושי ליצירת גרף של "תגובות חיוביות ושליליות אחרונות" עבור מוצר, לדוגמה.

ניתן לחפש באמצעות טווח של ערכים (כולל), שאלה אחת או יותר, ולפי תאריך התחלה (כולל).

מבנה התגובה הוא כדלקמן:

[inline-code-attrs-start title = 'מבנה QuestionResultsCombinedWithCommentsResponse'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SimpleComment {
    id: string
    commenterName: string
    userId?: string
    date: string
    commentHTML: string
}

interface SimpleQuestionResult {
    id: string
    value: number
}

interface CommentAndResult {
    comment: SimpleComment
    result: SimpleQuestionResult
}

interface QuestionResultsCombinedWithCommentsResponse {
    /** מחרוזת תאריך המייצגת מתי הנתונים חושבו, מכיוון שהם עשויים להגיע ממטמון. **/
    createdAt: string
    results: CommentAndResult[]
}
[inline-code-end]

להלן פרמטרי השאילתה הזמינים לצבירה:

[inline-code-attrs-start title = 'מבנה בקשת QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsAggregateRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** ניתן לצבור תוצאות עבור שאלה אחת או יותר. **/
    questionId: string | string[]
    startDate?: string | number
    urlId?: string
    minValue: number
    maxValue: number
    limit?: number
    forceRecalculate?: boolean
}
[inline-code-end]

להלן דוגמה לבקשה:

[inline-code-attrs-start title = 'דוגמה ל-QuestionResultsCombineComments'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/question-results-aggregation/combine/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&questionId=some-question-id&minValue=5&maxValue=10'
[inline-code-end]

דוגמה לתגובה:

[inline-code-attrs-start title = 'דוגמה לתגובת QuestionResultsCombineComments'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "createdAt": "2023-08-30T00:00:00.000Z",
    "results": [
        {
            "comment": {
                "id": "some-id",
                "commentHTML": "test-2",
                "commenterName": "Test",
                "date": "2023-08-30T00:00:00.000Z",
                "userId": "some-user-id"
            },
            "result": {
                "id": "some-id",
                "value": 10
            }
        },
        {
            "comment": {
                "id": "some-id",
                "commentHTML": "test-0",
                "commenterName": "Some Name",
                "date": "2023-08-30T00:00:00.000Z",
                "userId": "some-user-id"
            },
            "result": {
                "id": "some-id",
                "value": 5
            }
        }
    ]
}
[inline-code-end]

[inline-code-attrs-start title = 'מבנה תגובת QuestionResultsCombineComments'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface QuestionResultsCombineCommentsResponse {
    status: 'success' | 'failed'
    /** נכלל במקרה של כישלון. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** נכלל במקרה של כישלון. **/
    reason?: string
    data: QuestionResultsCombinedWithCommentsResponse
}
[inline-code-end]

### הערות על מטמון ועלות

- כאשר מצוין `forceRecalculate` העלות היא תמיד `10`, במקום `2` הרגיל.
- אם המטמון פג תוקף והנתונים מחושבים מחדש, העלות עדיין קבועה `2` אם `forceRecalculate` לא מצוין.
- הדבר נועד לעודד שימוש במטמון.