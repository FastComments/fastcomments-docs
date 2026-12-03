## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| id | String | はい |  |

## レスポンス

戻り値: [`ApiGetUserBadgeProgressResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/api_get_user_badge_progress_response.rs)

## 例

[inline-code-attrs-start title = 'get_user_badge_progress_by_id の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_badge_progress() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetUserBadgeProgressByIdParams {
        tenant_id: String::from("acme-corp-tenant"),
        id: String::from("user_9f2a7c"),
    };

    let response: ApiGetUserBadgeProgressResponse =
        get_user_badge_progress_by_id(&configuration, params).await?;

    if let Some(badge_progress) = &response.badge_progress {
        println!("Badge progress: {:?}", badge_progress);
    }

    Ok(())
}
[inline-code-end]