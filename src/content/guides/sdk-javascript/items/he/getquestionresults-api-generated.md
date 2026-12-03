## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| urlId | string | לא |  |
| userId | string | לא |  |
| startDate | string | לא |  |
| questionId | string | לא |  |
| questionIds | string | לא |  |
| skip | number | לא |  |

## תגובה

מחזיר: [`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionResultsResponse.ts)

## דוגמה

[inline-code-attrs-start title = 'דוגמת getQuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a5b6a8c9f2d1a3b4c5d6e7f';
const urlId: string = 'blog-post-123';
const userId: string = 'user_48291';
const startDate: string = '2024-01-01';
const skip: number = 0;

const response: GetQuestionResultsResponse = await getQuestionResults(
  tenantId,
  urlId,
  userId,
  startDate,
  undefined,
  undefined,
  skip
);

const status: string = response.status;
const results: APIQuestionResult[] = response.results ?? [];
const firstResult: APIQuestionResult | undefined = results[0];

if (firstResult) {
  console.log(`Question ${firstResult.questionId}: ${firstResult.count} responses`);
}
[inline-code-end]