## Parametri

| Nome | Tipo | Obbligatorio | Descrizione |
|------|------|----------|-------------|
| tenantId | string | Sì |  |
| questionId | string | No |  |
| questionIds | Array<string> | No |  |
| urlId | string | No |  |
| startDate | Date | No |  |
| forceRecalculate | boolean | No |  |
| minValue | number | No |  |
| maxValue | number | No |  |
| limit | number | No |  |

## Risposta

Restituisce: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CombineQuestionResultsWithCommentsResponse.ts)

## Esempio

[inline-code-attrs-start title = 'Esempio di combineCommentsWithQuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
console.log('Ricalcolato:', `${results.count} risultati`);
if (firstResult) {
    console.log(firstResult.comment.comment.html);
}
[inline-code-end]