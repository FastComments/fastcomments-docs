## Parametri

| Naziv | Tip | Obavezno | Opis |
|------|------|----------|-------------|
| user_id | String | Ne |  |
| direction | models::SortDirections | Ne |  |
| replies_to_user_id | String | Ne |  |
| page | f64 | Ne |  |
| includei10n | bool | Ne |  |
| locale | String | Ne |  |
| is_crawler | bool | Ne |  |

## Odgovor

Vraća: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_comments_for_user_response.rs)

## Primjer

[inline-code-attrs-start title = 'Primjer za get_comments_for_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetCommentsForUserParams {
    user_id: Some(String::from("user-48210")),
    direction: Some(models::SortDirections::Desc),
    replies_to_user_id: Some(String::from("user-19543")),
    page: Some(1.0),
    includei10n: Some(true),
    locale: Some(String::from("en-US")),
    is_crawler: Some(false),
};

let response: GetCommentsForUserResponse = get_comments_for_user(&configuration, params).await?;

for comment in &response.comments {
    println!("Comment {} by {}: {}", comment.id, comment.user_id, comment.comment_html);
}
[inline-code-end]