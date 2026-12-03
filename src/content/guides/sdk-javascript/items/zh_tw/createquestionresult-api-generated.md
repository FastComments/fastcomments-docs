## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| createQuestionResultBody | CreateQuestionResultBody | 是 |  |

## 回應

回傳:[`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateQuestionResultResponse.ts)

## 範例

[inline-code-attrs-start title = 'createQuestionResult 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

console.log(response.status === APIStatus.SUCCESS ? '結果已儲存' : '失敗');
[inline-code-end]