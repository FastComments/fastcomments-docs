## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| id | string | 是 |  |
| updateQuestionConfigBody | UpdateQuestionConfigBody | 是 |  |

## 回應

回傳:[`APIEmptyResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIEmptyResponse.ts)

## 範例

[inline-code-attrs-start title = 'updateQuestionConfig 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a7c9f1e2b3d4a6789012345';

const updateBody: UpdateQuestionConfigBody = {
  question: 'What language do you prefer?',
  type: 'single-select',
  customOptions: [
    { text: 'TypeScript', order: 1 },
    { text: 'JavaScript', order: 2 }
  ],
  subQuestions: [
    {
      question: 'Why do you prefer it?',
      type: 'text',
      condition: {
        operator: 'equals' as QuestionConditionOperator,
        questionId: 'q1',
        answer: 'TypeScript'
      } as QuestionCondition
    }
  ]
};

const result: APIEmptyResponse = await updateQuestionConfig(
  tenantId,
  '6f8d2c1a9b0e4f5678901234',
  updateBody
);

console.log(result.status);
[inline-code-end]