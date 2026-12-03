Verilen yorumları widget yerel diline çevirir. Yalnızca eşleşen widget özelleştirme kuralında Comment Translation (Yorum Çevirisi) Automatic (Otomatik) veya Manual (Manuel) olarak ayarlandığında kullanılabilir.

## Parametreler

| Ad | Tür | Zorunlu | Açıklama |
|------|------|----------|-------------|
| tenantId | string | Evet |  |
| urlId | string | Evet |  |
| commentTranslationsRequest | CommentTranslationsRequest | Hayır |  |
| options | TranslateCommentsOptions | Hayır |  |

## Yanıt

Döndürülen değer: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## Örnek

[inline-code-attrs-start title = 'translateComments Örneği'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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