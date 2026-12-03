주어진 댓글들을 위젯 로캘에 맞게 번역합니다. 일치하는 위젯 커스터마이징 규칙의 Comment Translation이 Automatic 또는 Manual로 설정된 경우에만 사용할 수 있습니다.

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenantId | string | 예 |  |
| urlId | string | 예 |  |
| commentTranslationsRequest | CommentTranslationsRequest | 아니요 |  |
| options | TranslateCommentsOptions | 아니요 |  |

## 응답

반환값: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## 예제

[inline-code-attrs-start title = 'translateComments 예제'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.translateComments(
  tenantId = "my-tenant-123",
  urlId = "news/article-title",
  commentTranslationsRequest = CommentTranslationsRequest(),
  options = TranslateCommentsOptions()
)

if response.isSome:
  let translations = response.get()
  echo "Translations retrieved successfully"
else:
  echo "Failed to translate comments: ", httpResponse.status
[inline-code-end]