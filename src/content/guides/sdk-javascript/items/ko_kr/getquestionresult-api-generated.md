## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| id | string | 예 |  |

## 응답

반환값: [`GetQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionResultResponse.ts)

## 예제

[inline-code-attrs-start title = 'getQuestionResult 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'fastcomments-prod';
const questionId: string = 'qst_9f8e7d6c5b4a';

const result: GetQuestionResultResponse = await getQuestionResult(tenantId, questionId);

const status: APIStatus = result.status;
const questionResult: APIQuestionResult | undefined = result.questionResult;
const totalResponses: number = questionResult?.total ?? 0;

if (questionResult) {
  for (const item: MetaItem of questionResult.results) {
    console.log(`Answer: ${item.answer}, Count: ${item.count}`);
  }
}
[inline-code-end]