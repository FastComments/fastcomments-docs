הצבעה על סקר, או העברת הצבעה קיימת לאפשרות אחרת. למצביע יש לכל היותר הצבעה אחת לכל סקר, ולכן קריאה נוספת לפונקציה זו עבור אותו מצביע מעבירה את הצבעתו במקום להוסיף הצבעה נוספת.

פעולה זו כפופה להגדרות הסקרים של האתר: אם ההצבעה מוגדרת למשתמשים מחוברים בלבד, הצבעה עם [inline-code-start]anonUserId[inline-code-end] בלבד תידחה, והצבעות אנונימיות מוגבלות בקצב לפי IP לכל סקר.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| createPollVoteBody | CreatePollVoteBody | כן |  |

## תשובה

מחזיר: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/CreatePollVoteResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-createPollVote'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CreatePollVoteBody pollVoteBody;
pollVoteBody.setPollId(U("poll-abc123"));
pollVoteBody.setOptionId(U("option-456"));
pollVoteBody.setVisitorId(U("visitor-7890"));

api->createPollVote(U("my-tenant-123"), pollVoteBody)
    .then([](std::shared_ptr<CreatePollVoteResponse> response)
    {
        if (response->getStatus() == U("success"))
        {
            std::wcout << U("Vote recorded successfully.") << std::endl;
        }
        else
        {
            std::wcout << U("Vote failed.") << std::endl;
        }
    })
    .wait();
[inline-code-end]