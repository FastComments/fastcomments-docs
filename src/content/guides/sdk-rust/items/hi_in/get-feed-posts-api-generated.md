req
tenantId
afterId

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| after_id | String | नहीं |  |
| limit | i32 | नहीं |  |
| tags | Vec<String> | नहीं |  |

## प्रतिक्रिया

रिटर्न: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_feed_posts_response.rs)

## उदाहरण

[inline-code-attrs-start title = 'get_feed_posts उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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