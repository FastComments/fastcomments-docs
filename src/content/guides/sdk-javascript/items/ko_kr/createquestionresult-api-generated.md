## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| createQuestionResultBody | CreateQuestionResultBody | 예 |  |

## 응답

반환값: [`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateQuestionResultResponse.ts)

## 예제

[inline-code-attrs-start title = 'createQuestionResult 예제'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const createQuestionResultBody: CreateQuestionResultBody = {
  questionId: 'q-9921',
  userId: 'user_5f2e88c1',
  answer: 'Very satisfied',
  meta: {
    source: 'survey-widget' as MetaItem extends never ? string : string,
    sessionId: 'sess_8d21f0'
  } as { [key: string]: MetaItem }
} as CreateQuestionResultBody;

const response: CreateQuestionResultResponse = await createQuestionResult(
  tenantId,
  createQuestionResultBody
);

console.log(response.status === APIStatus.SUCCESS ? '결과가 저장되었습니다' : '실패했습니다');
[inline-code-end]