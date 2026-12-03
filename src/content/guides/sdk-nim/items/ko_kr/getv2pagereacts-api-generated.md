## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| options | GetV2PageReactsOptions | 아니요 |  |

## 응답

반환값: [`Option[GetV2PageReacts]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_v2_page_reacts.nim)

## 예제

[inline-code-attrs-start title = 'getV2PageReacts 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getV2PageReacts(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  options = GetV2PageReactsOptions()
)

if response.isSome:
  let pageReacts = response.get()
  echo "페이지 리액션을 성공적으로 가져왔습니다"
else:
  echo "페이지 리액션 가져오기 실패: ", httpResponse.status
[inline-code-end]