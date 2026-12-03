עריכת סקר במקום, תוך שמירה על המניינים שלו: שינוי השאלה, שינוי תווית של אפשרות, סגירה או פתיחה מחדש שלו,
או שינוי מי רשאי לראות את המצביעים. אפשרויות ממוענות לפי id - כדי להוסיף, להסיר או לסדר מחדש אותן, יש לשלוח PUT עם הרשימה המלאה.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| commentId | string | כן |  |
| commentPollPatch | CommentPollPatch | לא |  |

## תגובה

מחזיר: [`Option[SavePollResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_save_poll_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמת patchPoll'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.patchPoll(
  tenantId = "my-tenant-123",
  commentId = "comment-abc-456",
  commentPollPatch = CommentPollPatch(question = "What's your favorite language?", choices = @["Nim", "Python", "Rust"], allowMultipleChoices = false)
)

if response.isSome:
  let savedPoll = response.get()
  echo "Poll saved with id: ", savedPoll.id
else:
  echo "Request failed with status: ", httpResponse.status
[inline-code-end]