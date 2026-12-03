頁面的按讚數，可選擇包含按讚的使用者。

## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| include_user_info | models::PageReactIncludeUserInfo | 否 |  |

## 回應

回傳:[`GetPageLikesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_likes_api_response.rs)

## 範例

[inline-code-attrs-start title = 'get_page_likes 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetPageLikesParams {
    tenant_id: String::from("acme-corp-tenant"),
    url_id: String::from("news/article-rust-1-85-release"),
    include_user_info: Some(models::PageReactIncludeUserInfo::Yes),
};

let response: GetPageLikesApiResponse = get_page_likes(configuration, params).await?;

let like_count = response.like_count;
let users: &[models::PageReactUser] = response.users.as_slice();

println!("Total likes: {}", like_count);
for user in users {
    println!("Liked by: {}", user.name);
}
[inline-code-end]