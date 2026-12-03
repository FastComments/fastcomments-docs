## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | हाँ |  |

## प्रतिक्रिया

लौटाता है: [`Option[GetPollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'getPoll उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-4f8a2b1c9d"
)

if response.isSome:
  let poll = response.get()
  echo "पोल सफलतापूर्वक प्राप्त हुआ: ", poll.pollId
else:
  echo "पोल नहीं मिला। HTTP स्थिति: ", httpResponse.status
[inline-code-end]