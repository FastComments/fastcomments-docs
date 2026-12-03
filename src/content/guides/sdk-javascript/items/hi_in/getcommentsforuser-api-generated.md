## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| userId | string | नहीं |  |
| direction | SortDirections | नहीं |  |
| repliesToUserId | string | नहीं |  |
| page | number | नहीं |  |
| includei10n | boolean | नहीं |  |
| locale | string | नहीं |  |
| isCrawler | boolean | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCommentsForUserResponse.ts)

## उदाहरण

[inline-code-attrs-start title = 'getCommentsForUser उदाहरण'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const userId: string = 'user_4821a9f3e2';
const direction: SortDirections = 'DESC';
const page: number = 1;
const locale: string = 'en';

const response: GetCommentsForUserResponse = await getCommentsForUser({
    userId,
    direction,
    page,
    locale,
    includei10n: true
});

const comments: PublicCommentWithPage[] = response.comments;
comments.forEach((comment: PublicCommentWithPage) => {
    const commenterName: string = comment.user && comment.user.name ? comment.user.name : 'Anonymous';
    console.log(`${commenterName}: ${comment.comment}`);
});
[inline-code-end]