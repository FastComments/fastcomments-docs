पोल को उसके कमेंट से हटाएँ, साथ ही उस पर डाले गए सभी वोट भी। कमेंट स्वयं अछूता रहता है।

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'deletePoll उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "पोल सफलतापूर्वक हटाया गया: ", response.get()
else:
  echo "पोल हटाने में विफल, HTTP स्थिति: ", httpResponse.status
[inline-code-end]