## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenantId | string | はい |  |
| id | string | はい |  |

## レスポンス

戻り値: [`GetQuestionConfigResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionConfigResponse.ts)

## 例

[inline-code-attrs-start title = 'getQuestionConfig の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'abc123def456';
const questionId: string = 'q_789xyz';

const response: GetQuestionConfigResponse = await getQuestionConfig(tenantId, questionId);

const status: APIStatus = response.status;
const questionConfig: APIQuestionConfig = response.questionConfig;
const options: APIQuestionConfigOption[] = questionConfig.options ?? [];
const subQuestionCondition: SubQuestionCondition | undefined = questionConfig.subQuestionCondition;
const questionCondition: QuestionCondition | undefined = questionConfig.condition;

console.log(`Question ${questionId} config:`, status, options.length, subQuestionCondition, questionCondition);
[inline-code-end]