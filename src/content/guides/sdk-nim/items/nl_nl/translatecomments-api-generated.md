Vertaalt de opgegeven reacties naar de widget-locale. Alleen beschikbaar wanneer de overeenkomstige widget-aanpassingsregel Comment Translation is ingesteld op Automatic of Manual.

## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| tenantId | string | Ja |  |
| urlId | string | Ja |  |
| commentTranslationsRequest | CommentTranslationsRequest | Nee |  |
| options | TranslateCommentsOptions | Nee |  |

## Response

Retourneert: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Voorbeeld

[inline-code-attrs-start title = 'translateComments Voorbeeld'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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