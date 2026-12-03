## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| options | GetV1PageLikesOptions | 아니오 |  |

## 응답

반환값: [`Option[GetV1PageLikes]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v1_page_likes.nim)

## 예제

[inline-code-attrs-start title = 'getV1PageLikes 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV1PageLikes(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV1PageLikesOptions()
)

if response.isSome:
  let pageLikes = response.get()
  echo "페이지 좋아요를 성공적으로 가져왔습니다"
else:
  echo "페이지 좋아요를 가져오지 못했습니다: ", httpResponse.status
[inline-code-end]