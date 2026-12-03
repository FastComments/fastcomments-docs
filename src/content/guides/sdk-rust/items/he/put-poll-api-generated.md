צירוף סקר לתגובה, או הגדרת המצב המלא של הסקר שכבר קיים לה.

האפשרויות מותאמות לפי id: אפשרות שנשלחת עם ה-id של אפשרות קיימת שומרת על ההצבעות שלה (ומקבלת את
התווית והמיקום החדשים), אפשרות שנשלחת ללא id מתווספת, ואפשרויות קיימות שהושמטו מהרשימה
מוסרות יחד עם ההצבעות שניתנו להן.

אם לא נשמר אף id של אפשרות קיימת בסקר שיש בו הצבעות, כל ההצבעות יימחקו, ולכן נדרש replaceVotes=true.

## פרמטרים

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| comment_id | String | Yes |  |
| comment_poll_put_input | models::CommentPollPutInput | Yes |  |
| replace_votes | bool | No |  |

## תשובה

מחזיר: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמת put_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = PutPollParams {
    tenant_id: "acme-corp-tenant".to_string(),
    comment_id: "comment-8f3a2b1c".to_string(),
    comment_poll_put_input: models::CommentPollPutInput {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOptionInput {
                label: Some("Dark mode".to_string()),
                order: Some(1),
            },
            models::CommentPollOptionInput {
                label: Some("Mobile app".to_string()),
                order: Some(2),
            },
        ]),
        ..Default::default()
    },
    replace_votes: Some(true),
};

let response: SavePollResponse = put_poll(&configuration, params).await?;
println!("Saved poll with status: {:?}", response.status);
[inline-code-end]