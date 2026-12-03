הצבעה על סקר, או העברת הצבעה קיימת לאפשרות אחרת. למצביע יש לכל היותר הצבעה אחת לכל סקר, ולכן קריאה חוזרת עבור אותו מצביע מעבירה את הצבעתו במקום להוסיף הצבעה נוספת.

פעולה זו מצייתת להגדרות הסקר של האתר: אם ההצבעה מוגדרת למשתמשים מחוברים בלבד, הצבעה עם [inline-code-start]anonUserId[inline-code-end] בלבד תידחה, והצבעות אנונימיות מוגבלות בקצב לפי IP לכל סקר.

## פרמטרים

| שם | סוג | חובה | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| create_poll_vote_body | models::CreatePollVoteBody | כן |  |

## תגובה

מחזיר: [`CreatePollVoteResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_poll_vote_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-create_poll_vote'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = CreatePollVoteParams {
    tenant_id: "acme-corp-tenant".to_string(),
    create_poll_vote_body: models::CreatePollVoteBody {
        poll_id: "poll_8f2b7c9d".to_string(),
        option_id: "option_blue_theme".to_string(),
        comment_id: Some("comment_1a2b3c4d".to_string()),
        url: Some("news/article".to_string()),
        user_id: Some("user_9d8e7f".to_string()),
    },
};

let response = create_poll_vote(&configuration, params).await?;
println!("Vote recorded: {:?}", response);
[inline-code-end]