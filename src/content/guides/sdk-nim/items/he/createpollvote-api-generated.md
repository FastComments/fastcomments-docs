הצבעה על סקר, או העברת הצבעה קיימת לאפשרות אחרת. למצביע יש לכל היותר הצבעה אחת לכל
סקר, ולכן קריאה חוזרת עבור אותו מצביע מעבירה את הצבעתו במקום להוסיף הצבעה נוספת.

הפעולה כפופה להגדרות הסקרים של האתר: אם ההצבעה מוגדרת למשתמשים מחוברים בלבד, הצבעה
עם [inline-code-start]anonUserId[inline-code-end] בלבד תידחה, והצבעות אנונימיות מוגבלות בקצב לפי IP לכל סקר.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| createPollVoteBody | CreatePollVoteBody | לא |  |

## תגובה

מחזיר: [`Option[CreatePollVoteResponse]`](https://github.com/FastComments/fastcomments-nim/blob/master/client/fastcomments/models/model_create_poll_vote_response.nim)

## דוגמה

[inline-code-attrs-start title = 'דוגמת createPollVote'; type = 'nim'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let (response, httpResponse) = client.createPollVote(
  tenantId = "my-tenant-123",
  createPollVoteBody = CreatePollVoteBody(pollId: "poll-abc-456", answerIds: @["answer-1"])
)

if response.isSome:
  echo response.get().status
else:
  echo "Vote failed: ", httpResponse.status
[inline-code-end]