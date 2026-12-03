## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| id | string | Sí |  |

## Respuesta

Devuelve: [`GetQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetQuestionResultResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getQuestionResult'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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