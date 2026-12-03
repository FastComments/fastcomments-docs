## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| createQuestionResultBody | CreateQuestionResultBody | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`CreateQuestionResultResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/CreateQuestionResultResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'createQuestionResult उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

console.log(response.status === APIStatus.SUCCESS ? 'Result saved' : 'Failed');
[inline-code-end]