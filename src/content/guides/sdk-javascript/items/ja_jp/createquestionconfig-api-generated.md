## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| createQuestionConfigBody | CreateQuestionConfigBody | はい |  |

## レスポンス

戻り値: [`CreateQuestionConfigResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateQuestionConfigResponse.ts)

## 例

[inline-code-attrs-start title = 'createQuestionConfig の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';

const createQuestionConfigBody: CreateQuestionConfigBody = {
  config: [
    {
      question: 'この記事をどのように評価しますか？',
      required: true,
      customOptions: [
        { label: '非常に役立った', value: '5' },
        { label: 'やや役立った', value: '3' }
      ],
      subQuestions: [
        {
          question: '最も役立った点は何ですか？',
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