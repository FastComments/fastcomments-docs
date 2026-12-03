מתרגם את התגובות הנתונות ללוקל של הווידג'ט. זמין רק כאשר כלל ההתאמה האישית של הווידג'ט מוגדר עם Comment Translation כ-Automatic או Manual.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| urlId | string | כן |  |
| commentTranslationsRequest | CommentTranslationsRequest | לא |  |
| options | TranslateCommentsOptions | לא |  |

## תשובה

מחזיר: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמת translateComments'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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