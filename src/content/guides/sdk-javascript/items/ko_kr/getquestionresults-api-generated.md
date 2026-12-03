## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 아니요 |  |
| userId | string | 아니요 |  |
| startDate | string | 아니요 |  |
| questionId | string | 아니요 |  |
| questionIds | string | 아니요 |  |
| skip | number | 아니요 |  |

## 응답

반환값: [`GetQuestionResultsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionResultsResponse.ts)

## 예제

[inline-code-attrs-start title = 'getQuestionResults 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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