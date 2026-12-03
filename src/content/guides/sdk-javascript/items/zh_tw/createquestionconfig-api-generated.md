## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createQuestionConfigBody | CreateQuestionConfigBody | 是 |  |

## 回應

回傳:[`CreateQuestionConfigResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateQuestionConfigResponse.ts)

## 範例

[inline-code-attrs-start title = 'createQuestionConfig 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const createQuestionConfigBody: CreateQuestionConfigBody = {
  config: [
    {
      question: 'How would you rate this article?',
      required: true,
      customOptions: [
        { label: 'Very helpful', value: '5' },
        { label: 'Somewhat helpful', value: '3' }
      ],
      subQuestions: [
        {
          question: 'What did you find most useful?',
          type: 'text',
          condition: { optionValue: '5', operator: 'contains' as QuestionConditionOperator }
        }
      ]
    }
  ]
};

const response: CreateQuestionConfigResponse = await createQuestionConfig(tenantId, createQuestionConfigBody);
const status: APIStatus = response.status;
[inline-code-end]