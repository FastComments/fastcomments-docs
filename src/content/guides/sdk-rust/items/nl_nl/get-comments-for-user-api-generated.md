## Parameters

| Naam | Type | Verplicht | Beschrijving |
|------|------|----------|-------------|
| user_id | String | Nee |  |
| direction | models::SortDirections | Nee |  |
| replies_to_user_id | String | Nee |  |
| page | f64 | Nee |  |
| includei10n | bool | Nee |  |
| locale | String | Nee |  |
| is_crawler | bool | Nee |  |

## Response

Retourneert: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_comments_for_user_response.rs)

## Voorbeeld

[inline-code-attrs-start title = 'get_comments_for_user Voorbeeld'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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