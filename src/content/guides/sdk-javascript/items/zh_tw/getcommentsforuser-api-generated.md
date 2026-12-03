## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| userId | string | 否 |  |
| direction | SortDirections | 否 |  |
| repliesToUserId | string | 否 |  |
| page | number | 否 |  |
| includei10n | boolean | 否 |  |
| locale | string | 否 |  |
| isCrawler | boolean | 否 |  |

## 回應

回傳:[`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCommentsForUserResponse.ts)

## 範例

[inline-code-attrs-start title = 'getCommentsForUser 範例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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