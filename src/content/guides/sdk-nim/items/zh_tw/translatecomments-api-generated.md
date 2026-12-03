將給定的留言翻譯為小工具的語言設定。僅在對應的小工具自訂規則將 Comment Translation 設定為 Automatic 或 Manual 時可用。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenantId | string | 是 |  |
| urlId | string | 是 |  |
| commentTranslationsRequest | CommentTranslationsRequest | 否 |  |
| options | TranslateCommentsOptions | 否 |  |

## 回應

回傳:[`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## 範例

[inline-code-attrs-start title = 'translateComments 範例'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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