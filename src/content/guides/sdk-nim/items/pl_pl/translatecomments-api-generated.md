Tłumaczy podane komentarze na język widgetu. Dostępne tylko wtedy, gdy odpowiadająca reguła dostosowania widgetu ma ustawione Comment Translation na Automatic lub Manual.

## Parametry

| Nazwa | Typ | Wymagany | Opis |
|------|------|----------|-------------|
| tenantId | string | Tak |  |
| urlId | string | Tak |  |
| commentTranslationsRequest | CommentTranslationsRequest | Nie |  |
| options | TranslateCommentsOptions | Nie |  |

## Odpowiedź

Zwraca: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Przykład

[inline-code-attrs-start title = 'Przykład translateComments'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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