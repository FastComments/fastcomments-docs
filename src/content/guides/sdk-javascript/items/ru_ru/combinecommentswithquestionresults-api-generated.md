## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenantId | string | Да |  |
| questionId | string | Нет |  |
| questionIds | Array<string> | Нет |  |
| urlId | string | Нет |  |
| startDate | Date | Нет |  |
| forceRecalculate | boolean | Нет |  |
| minValue | number | Нет |  |
| maxValue | number | Нет |  |
| limit | number | Нет |  |

## Ответ

Возвращает: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CombineQuestionResultsWithCommentsResponse.ts)

## Пример

[inline-code-attrs-start title = 'Пример combineCommentsWithQuestionResults'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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
console.log('Recalculated:', `${results.count} results`);
if (firstResult) {
    console.log(firstResult.comment.comment.html);
}
[inline-code-end]