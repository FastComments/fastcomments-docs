## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| id | string | Ναι |  |

## Απάντηση

Επιστρέφει: [`GetQuestionConfigResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionConfigResponse.ts)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getQuestionConfig'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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