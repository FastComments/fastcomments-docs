## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |
| updateQuestionConfigBody | UpdateQuestionConfigBody | はい |  |

## レスポンス

戻り値: [`APIEmptyResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/APIEmptyResponse.ts)

## 例

[inline-code-attrs-start title = 'updateQuestionConfig の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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