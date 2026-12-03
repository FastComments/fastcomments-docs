दिए गए कमेंट्स को विजेट लोकेल में अनुवादित करता है। केवल तब उपलब्ध जब संबंधित विजेट कस्टमाइज़ेशन नियम में Comment Translation को Automatic या Manual पर सेट किया गया हो।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| urlId | string | हाँ |  |
| commentTranslationsRequest | CommentTranslationsRequest | नहीं |  |
| options | TranslateCommentsOptions | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`Option[CommentTranslationsResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_comment_translations_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'translateComments उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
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