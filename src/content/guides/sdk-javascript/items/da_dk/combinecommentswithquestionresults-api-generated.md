## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| questionId | string | Nej |  |
| questionIds | Array<string> | Nej |  |
| urlId | string | Nej |  |
| startDate | Date | Nej |  |
| forceRecalculate | boolean | Nej |  |
| minValue | number | Nej |  |
| maxValue | number | Nej |  |
| limit | number | Nej |  |

## Svar

Returnerer: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CombineQuestionResultsWithCommentsResponse.ts)

## Eksempel

[inline-code-attrs-start title = 'combineCommentsWithQuestionResults Eksempel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
console.log('Genberegnet:', `${results.count} resultater`);
if (firstResult) {
    console.log(firstResult.comment.comment.html);
}
[inline-code-end]