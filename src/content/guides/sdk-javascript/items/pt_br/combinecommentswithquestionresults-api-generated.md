## Parâmetros

| Nome | Tipo | Obrigatório | Descrição |
|------|------|----------|-------------|
| tenantId | string | Sim |  |
| questionId | string | Não |  |
| questionIds | Array<string> | Não |  |
| urlId | string | Não |  |
| startDate | Date | Não |  |
| forceRecalculate | boolean | Não |  |
| minValue | number | Não |  |
| maxValue | number | Não |  |
| limit | number | Não |  |

## Resposta

Retorna: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CombineQuestionResultsWithCommentsResponse.ts)

## Exemplo

[inline-code-attrs-start title = 'Exemplo de combineCommentsWithQuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = '5a3a8b7c9d1e2f3a4b5c6d7e';

const response: CombineQuestionResultsWithCommentsResponse = await combineCommentsWithQuestionResults({
    tenantId,
    questionId: 'poll-2024-q3',
    questionIds: ['poll-2024-q3', 'poll-2024-q4'],
    urlId: 'blog-season-recap',
    startDate: new Date('2024-07-01T00:00:00Z'),
    forceRecalculate: false,
    minValue: 1,
    maxValue: 10,
    limit: 50
});

const results: APIQuestionResultsWithComments = response.results;
const firstResult: APIQuestionResultWithComment | undefined = results.results?.[0];
console.log('Recalculado:', `${results.count} resultados`);
if (firstResult) {
    console.log(firstResult.comment.comment.html);
}
[inline-code-end]