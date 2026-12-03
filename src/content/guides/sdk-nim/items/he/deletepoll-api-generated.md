הסרת הסקר מהתגובה שלו, יחד עם כל הצבעה שנרשמה בו. התגובה עצמה נותרת ללא שינוי.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |

## תגובה

מחזיר: [`Option[APIEmptyResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_api_empty_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-deletePoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.deletePoll(
  tenantId = "my-tenant-123",
  commentId = "comment-8f3a2b"
)

if response.isSome:
  echo "Poll deleted successfully: ", response.get()
else:
  echo "Failed to delete poll, HTTP status: ", httpResponse.status
[inline-code-end]