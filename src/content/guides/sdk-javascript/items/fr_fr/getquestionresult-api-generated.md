## Paramètres

| Nom | Type | Requis | Description |
|------|------|----------|-------------|
| tenantId | string | Oui |  |
| id | string | Oui |  |

## Réponse

Retourne : [`GetQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionResultResponse.ts)

## Exemple

[inline-code-attrs-start title = 'Exemple getQuestionResult'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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