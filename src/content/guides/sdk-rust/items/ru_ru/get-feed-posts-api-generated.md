req
tenantId
afterId

## Параметры

| Имя | Тип | Обязательный | Описание |
|------|------|----------|-------------|
| tenant_id | String | Да |  |
| after_id | String | Нет |  |
| limit | i32 | Нет |  |
| tags | Vec<String> | Нет |  |

## Ответ

Возвращает: [`GetFeedPostsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_feed_posts_response.rs)

## Пример

[inline-code-attrs-start title = 'Пример get_feed_posts'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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