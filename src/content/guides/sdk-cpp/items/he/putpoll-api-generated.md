צרפו סקר לתגובה, או הגדירו את המצב המלא של הסקר שכבר קיים בה.

האפשרויות מותאמות לפי id: אפשרות שנשלחת עם ה-id של אפשרות קיימת שומרת על ההצבעות שלה (ומקבלת את
התווית והמיקום החדשים), אפשרות שנשלחת ללא id מתווספת, ואפשרויות קיימות שלא נכללו ברשימה
מוסרות יחד עם ההצבעות שהוטלו עליהן.

אם לא נשמר אף id של אפשרות קיימת בסקר שיש בו הצבעות, כל ההצבעות יימחקו, ולכן נדרש replaceVotes=true.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenantId | string | Yes |  |
| commentId | string | Yes |  |
| commentPollPutInput | CommentPollPutInput | Yes |  |
| replaceVotes | bool | No |  |

## תשובה

מחזיר: [`SavePollResponse`](https://github.com/FastComments/fastcomments-cpp/blob/master/client/include/FastCommentsClient/model/SavePollResponse.h)

## דוגמה

[inline-code-attrs-start title = 'דוגמת putPoll'; type = 'cpp'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
CommentPollPutInput pollInput;
pollInput.setAnswerId(U("answer-4821"));

api->putPoll(
    utility::string_t(U("my-tenant-123")),
    utility::string_t(U("comment-987654321")),
    pollInput,
    boost::optional<bool>(false)
).then([](pplx::task<std::shared_ptr<SavePollResponse>> task) {
    try {
        auto response = task.get();
        if (response->status == U("success")) {
            ucout << U("Poll vote saved successfully") << std::endl;
        }
    } catch (const std::exception& e) {
        ucout << U("Error: ") << e.what() << std::endl;
    }
});
[inline-code-end]