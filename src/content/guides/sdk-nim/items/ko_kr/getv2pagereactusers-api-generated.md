## 매개변수

| 이름 | 타입 | 필수 여부 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| id | string | 아니요 |  |
| sso | string = "" | 아니요 |  |

## 응답

반환값: [`Option[GetV2PageReactUsersResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_react_users_response.nim)

## 예제

[inline-code-attrs-start title = 'getV2PageReactUsers 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReactUsers(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  id = "",
  sso = ""
)

if response.isSome:
  let reactUsers = response.get()
  echo "페이지 반응 사용자를 성공적으로 가져왔습니다"
else:
  echo "페이지 반응 사용자를 가져오지 못했습니다: ", httpResponse.status
[inline-code-end]