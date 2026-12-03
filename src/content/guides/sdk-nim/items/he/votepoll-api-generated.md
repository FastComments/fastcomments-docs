## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| votePollBody | VotePollBody | No |  |
| options | VotePollOptions | No |  |

## תגובה

מחזיר: [`Option[VotePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_vote_poll_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-votePoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.votePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  votePollBody = VotePollBody(optionId = "option-1"),
  options = VotePollOptions()
)

if response.isSome:
  let pollResponse = response.get()
  echo "Vote recorded successfully"
else:
  echo "Failed to vote: ", httpResponse.status
[inline-code-end]