## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| user_id | String | नहीं |  |
| direction | models::SortDirections | नहीं |  |
| replies_to_user_id | String | नहीं |  |
| page | f64 | नहीं |  |
| includei10n | bool | नहीं |  |
| locale | String | नहीं |  |
| is_crawler | bool | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: [`GetCommentsForUserResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_comments_for_user_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_comments_for_user उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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