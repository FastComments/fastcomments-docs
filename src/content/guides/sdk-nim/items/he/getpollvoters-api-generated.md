מי הצביע לאיזו אפשרות. סקרים אנונימיים לעולם לא מחזירים תשובה, וסקרים הפתוחים למנהלים בלבד מחזירים תשובה רק עבור מנהל או מנחה.

## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| commentId | string | כן |  |
| options | GetPollVotersOptions | לא |  |

## תשובה

מחזיר: [`Option[GetPollVoterNamesSuccessResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_get_poll_voter_names_success_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-getPollVoters'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.getPollVoters(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  options = GetPollVotersOptions()
)

if response.isSome:
  let voters = response.get()
  echo "Poll voters retrieved successfully"
else:
  echo "Failed to retrieve poll voters: ", httpResponse.status
[inline-code-end]