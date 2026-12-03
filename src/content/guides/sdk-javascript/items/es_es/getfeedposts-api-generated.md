req
tenantId
afterId

## Parámetros

| Nombre | Tipo | Requerido | Descripción |
|------|------|----------|-------------|
| tenantId | string | Sí |  |
| afterId | string | No |  |
| limit | number | No |  |
| tags | Array<string> | No |  |

## Respuesta

Devuelve: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-sdk-js/blob/main/src/generated/src/models/GetFeedPostsResponse.ts)

## Ejemplo

[inline-code-attrs-start title = 'Ejemplo de getFeedPosts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const tenantId: string = 'signin-titan-space';

const response: GetFeedPostsResponse = await getFeedPosts(tenantId, 'post-987654', 20, ['announcement', 'tech']);

const status: APIStatus = response.status;

const posts: APIFeedPost[] = response.posts;

const firstMedia: FeedPostMediaItem | undefined = posts[0]?.media?.[0];

const firstLink: FeedPostLink | undefined = posts[0]?.links?.[0];

console.log(status, posts.length, firstMedia, firstLink);
[inline-code-end]