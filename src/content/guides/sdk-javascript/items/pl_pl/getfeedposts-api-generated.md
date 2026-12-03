req
tenantId
afterId

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| afterId | string | Nie |  |
| limit | number | Nie |  |
| tags | Array<string> | Nie |  |

## Odpowiedź

Zwraca: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetFeedPostsResponse.ts)

## Przykład

[inline-code-attrs-start title = 'Przykład getFeedPosts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'signin-titan-space';

const response: GetFeedPostsResponse = await getFeedPosts(tenantId, 'post-987654', 20, ['announcement', 'tech']);

const status: APIStatus = response.status;

const posts: APIFeedPost[] = response.posts;

const firstMedia: FeedPostMediaItem | undefined = posts[0]?.media?.[0];

const firstLink: FeedPostLink | undefined = posts[0]?.links?.[0];

console.log(status, posts.length, firstMedia, firstLink);
[inline-code-end]