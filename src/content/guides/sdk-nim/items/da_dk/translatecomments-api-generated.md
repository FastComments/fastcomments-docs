Oversætter de givne kommentarer til widget-lokalet. Kun tilgængelig når den matchende widget-tilpasningsregel har Comment Translation sat til Automatic eller Manual.

## Parametre

| Navn | Type | Påkrævet | Beskrivelse |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| commentTranslationsRequest | CommentTranslationsRequest | Nej |  |
| options | TranslateCommentsOptions | Nej |  |

## Svar

Returnerer: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Eksempel

[inline-code-attrs-start title = 'translateComments Eksempel'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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