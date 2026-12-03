## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| questionId | string | नहीं |  |
| questionIds | Array<string> | नहीं |  |
| urlId | string | नहीं |  |
| startDate | Date | नहीं |  |
| forceRecalculate | boolean | नहीं |  |
| minValue | number | नहीं |  |
| maxValue | number | नहीं |  |
| limit | number | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`CombineQuestionResultsWithCommentsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CombineQuestionResultsWithCommentsResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'combineCommentsWithQuestionResults उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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