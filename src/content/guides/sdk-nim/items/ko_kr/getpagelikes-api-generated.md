페이지의 좋아요 수, 선택적으로 좋아요를 누른 사용자를 포함합니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| includeUserInfo | PageReactIncludeUserInfo | 아니요 |  |

## 응답

반환값: [`Option[GetPageLikesAPIResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_page_likes_api_response.nim)

## 예제

[inline-code-attrs-start title = 'getPageLikes 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  includeUserInfo = false
)

if response.isSome:
  let likes = response.get()
  echo "Page likes: ", likes
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]