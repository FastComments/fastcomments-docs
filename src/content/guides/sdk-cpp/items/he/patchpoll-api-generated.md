עריכת סקר במקום, תוך שמירה על ספירות ההצבעות שלו: שינוי השאלה, שינוי תווית של אפשרות, סגירה או פתיחה מחדש של הסקר,
או שינוי מי רשאי לראות את המצביעים. האפשרויות מזוהות לפי id - כדי להוסיף, להסיר או לסדר מחדש אותן, יש לשלוח PUT עם הרשימה המלאה.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenantId | string | כן |  |
| commentId | string | כן |  |
| commentPollPatch | CommentPollPatch | כן |  |

## תשובה

מחזיר: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-patchPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
utility::string_t tenantId = U("my-tenant-123");
utility::string_t commentId = U("comment-8f3a2b1c");

CommentPollPatch pollPatch;
pollPatch.setVoteCount(5);
pollPatch.setUserVote(U("option-1"));

api->patchPoll(tenantId, commentId, pollPatch).then([](std::shared_ptr<SavePollResponse> response) {
    if (response->getStatus() == U("success")) {
        ucout << U("Poll updated successfully") << std::endl;
    } else {
        ucout << U("Failed to update poll") << std::endl;
    }
});
[inline-code-end]