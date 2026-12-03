## Параметри

| Име | Тип | Задължителен | Описание |
|------|------|----------|-------------|
| user_id | String | Не |  |
| direction | models::SortDirections | Не |  |
| replies_to_user_id | String | Не |  |
| page | f64 | Не |  |
| includei10n | bool | Не |  |
| locale | String | Не |  |
| is_crawler | bool | Не |  |

## Отговор

Връща: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_comments_for_user_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример за get_comments_for_user'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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