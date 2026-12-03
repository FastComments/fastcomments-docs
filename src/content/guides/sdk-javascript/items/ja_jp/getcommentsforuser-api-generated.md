## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| userId | string | いいえ |  |
| direction | SortDirections | いいえ |  |
| repliesToUserId | string | いいえ |  |
| page | number | いいえ |  |
| includei10n | boolean | いいえ |  |
| locale | string | いいえ |  |
| isCrawler | boolean | いいえ |  |

## レスポンス

戻り値: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetCommentsForUserResponse.ts)

## 例

[inline-code-attrs-start title = 'getCommentsForUser の例'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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