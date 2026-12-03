עריכת סקר במקום, תוך שמירה על המניינים שלו: שינוי השאלה, שינוי תווית של אפשרות, סגירה או פתיחה מחדש של הסקר,
או שינוי מי רשאי לראות את המצביעים. האפשרויות ממוענות לפי id - כדי להוסיף, להסיר או לסדר מחדש אותן, יש לשלוח PUT עם הרשימה המלאה.

## פרמטרים

| שם | סוג | נדרש | תיאור |
|------|------|----------|-------------|
| tenant_id | String | כן |  |
| comment_id | String | כן |  |
| comment_poll_patch | models::CommentPollPatch | כן |  |

## תגובה

מחזיר: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## דוגמה

[inline-code-attrs-start title = 'דוגמה ל-patch_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn update_poll_example() -> Result<(), Error> {
    let patch = models::CommentPollPatch {
        question: Some("Which feature should we build next?".to_string()),
        options: Some(vec![
            models::CommentPollOption {
                id: Some("opt-dark-mode".to_string()),
                text: Some("Dark mode theming".to_string()),
                vote_count: Some(142),
            },
            models::CommentPollOption {
                id: Some("opt-export".to_string()),
                text: Some("CSV data export".to_string()),
                vote_count: Some(87),
            },
        ]),
        allow_multiple_answers: Some(false),
        ends_at: Some("2024-12-31T23:59:59Z".to_string()),
    };

    let params = PatchPollParams {
        tenant_id: "acme-corp-tenant".to_string(),
        comment_id: "comment_9f2a1b3c".to_string(),
        comment_poll_patch: patch,
    };

    let response: SavePollResponse = patch_poll(&configuration, params).await?;
    if response.status == "success" {
        println!("Poll updated for comment {}", params.comment_id);
    }
    Ok(())
}
[inline-code-end]