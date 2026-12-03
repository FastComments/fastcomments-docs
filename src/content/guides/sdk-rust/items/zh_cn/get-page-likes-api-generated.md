页面的点赞数，可选包含点赞的用户。

## 参数

| 名称 | 类型 | 必填 | 描述 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| include_user_info | models::PageReactIncludeUserInfo | 否 |  |

## 响应

返回：[`GetPageLikesApiResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_page_likes_api_response.rs)

## 示例

[inline-code-attrs-start title = 'get_page_likes 示例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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