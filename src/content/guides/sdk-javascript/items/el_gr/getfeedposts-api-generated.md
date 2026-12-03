req
tenantId
afterId

## Παράμετροι

| Όνομα | Τύπος | Απαιτείται | Περιγραφή |
|------|------|----------|-------------|
| tenantId | string | Ναι |  |
| afterId | string | Όχι |  |
| limit | number | Όχι |  |
| tags | Array<string> | Όχι |  |

## Απάντηση

Επιστρέφει: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetFeedPostsResponse.ts)

## Παράδειγμα

[inline-code-attrs-start title = 'Παράδειγμα getFeedPosts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'signin-titan-space';

const response: GetFeedPostsResponse = await getFeedPosts(tenantId, 'post-987654', 20, ['announcement', 'tech']);

const status: APIStatus = response.status;

const posts: APIFeedPost[] = response.posts;

const firstMedia: FeedPostMediaItem | undefined = posts[0]?.media?.[0];

const firstLink: FeedPostLink | undefined = posts[0]?.links?.[0];

console.log(status, posts.length, firstMedia, firstLink);
[inline-code-end]