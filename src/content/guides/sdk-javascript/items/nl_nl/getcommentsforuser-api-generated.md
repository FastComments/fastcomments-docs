## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| userId | string | Nee |  |
| direction | SortDirections | Nee |  |
| repliesToUserId | string | Nee |  |
| page | number | Nee |  |
| includei10n | boolean | Nee |  |
| locale | string | Nee |  |
| isCrawler | boolean | Nee |  |

## Response

Geeft terug: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCommentsForUserResponse.ts)

## Voorbeeld

[inline-code-attrs-start title = 'getCommentsForUser Voorbeeld'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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