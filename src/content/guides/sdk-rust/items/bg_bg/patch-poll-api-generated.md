Редактиране на анкета на място, като се запазват резултатите ѝ: промяна на въпроса, преименуване на опция, затваряне или повторно отваряне,
или промяна на това, кой може да вижда гласувалите. Опциите се адресират по id - за да добавите, премахнете или пренаредите опции, изпратете PUT с пълния списък.

## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| comment_id | String | Да |  |
| comment_poll_patch | models::CommentPollPatch | Да |  |

## Отговор

Връща: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Пример

[inline-code-attrs-start title = 'patch_poll Пример'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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