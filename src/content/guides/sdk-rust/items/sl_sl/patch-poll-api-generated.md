Uredite anketo na mestu, pri čemer ohranite njenih rezultatov: spremenite vprašanje, preimenujte možnost, zaprite ali ponovno odprite anketo,
ali spremenite, kdo lahko vidi volivce. Možnosti so naslovljene z id - za dodajanje, odstranjevanje ali prerazporeditev jih PUT s celotnim seznamom.

## Parametri

| Ime | Vrsta | Obvezno | Opis |
|------|------|----------|-------------|
| tenant_id | String | Da |  |
| comment_id | String | Da |  |
| comment_poll_patch | models::CommentPollPatch | Da |  |

## Odgovor

Vrne: [`SavePollResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/save_poll_response.rs)

## Primer

[inline-code-attrs-start title = 'Primer za patch_poll'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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