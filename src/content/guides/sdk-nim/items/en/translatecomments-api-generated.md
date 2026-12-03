Translates the given comments into the widget locale. Only available when the matching widget
customization rule has Comment Translation set to Automatic or Manual.

## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| urlId | string | Yes |  |
| commentTranslationsRequest | CommentTranslationsRequest | No |  |
| options | TranslateCommentsOptions | No |  |

## Response

Returns: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Example

[inline-code-attrs-start title = 'translateComments Example'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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
