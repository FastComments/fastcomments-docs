## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenantId | string | हाँ |  |
| commentId | string | हाँ |  |
| votePollBody | VotePollBody | नहीं |  |
| options | VotePollOptions | नहीं |  |

## प्रतिक्रिया

लौटाता है: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## उदाहरण

[inline-code-attrs-start title = 'votePoll उदाहरण'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "वोट सफलतापूर्वक दर्ज हुआ"
else:
  echo "वोट देने में विफल: ", httpResponse.status
[inline-code-end]