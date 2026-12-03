req
tenantId
afterId

## Parameter

| Name | Typ | Erforderlich | Beschreibung |
|------|------|----------|-------------|
| tenant_id | String | Ja |  |
| after_id | String | Nein |  |
| limit | i32 | Nein |  |
| tags | Vec<String> | Nein |  |

## Antwort

Gibt zurück: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_feed_posts_response.rs)

## Beispiel

[inline-code-attrs-start title = 'get_feed_posts Beispiel'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_feed_posts() -> Result<(), Error> {
    let configuration = configuration::Configuration::default();

    let params = GetFeedPostsParams {
        tenant_id: "acme-corp-tenant".to_string(),
        after_id: Some("post_987654321".to_string()),
        limit: Some(25),
        tags: Some(vec!["engineering".to_string(), "release-notes".to_string()]),
    };

    let response: GetFeedPostsResponse = get_feed_posts(&configuration, params).await?;

    let status: ApiStatus = response.status;
    for post in response.posts {
        let feed_post: ApiFeedPost = post;
        println!("Feed post: {:?}", feed_post);
    }

    Ok(())
}
[inline-code-end]