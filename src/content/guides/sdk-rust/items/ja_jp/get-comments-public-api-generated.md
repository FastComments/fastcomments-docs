req
tenantId
urlId

## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| url_id | String | はい |  |
| page | i32 | いいえ |  |
| direction | models::SortDirections | いいえ |  |
| sso | String | いいえ |  |
| skip | i32 | いいえ |  |
| skip_children | i32 | いいえ |  |
| limit | i32 | いいえ |  |
| limit_children | i32 | いいえ |  |
| count_children | bool | いいえ |  |
| fetch_page_for_comment_id | String | いいえ |  |
| include_config | bool | いいえ |  |
| count_all | bool | いいえ |  |
| includei10n | bool | いいえ |  |
| locale | String | いいえ |  |
| modules | String | いいえ |  |
| is_crawler | bool | いいえ |  |
| include_notification_count | bool | いいえ |  |
| as_tree | bool | いいえ |  |
| max_tree_depth | i32 | いいえ |  |
| use_full_translation_ids | bool | いいえ |  |
| parent_id | String | いいえ |  |
| search_text | String | いいえ |  |
| hash_tags | Vec<String> | いいえ |  |
| user_id | String | いいえ |  |
| custom_config_str | String | いいえ |  |
| after_comment_id | String | いいえ |  |
| before_comment_id | String | いいえ |  |
| question_id | String | いいえ |  |
| question_value | i32 | いいえ |  |

## レスポンス

戻り値: `GetCommentsResponseWithPresencePublicComment`

## 例

[inline-code-attrs-start title = 'get_comments_public の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
async fn fetch_comments() -> Result<(), Error> {
    let params = GetCommentsPublicParams {
        tenant_id: "acme-corp-tenant".to_string(),
        url_id: "news/article".to_string(),
        page: Some(1),
        direction: Some(models::SortDirections::Desc),
        limit: Some(25),
        limit_children: Some(5),
        count_children: Some(true),
        count_all: Some(true),
        as_tree: Some(true),
        max_tree_depth: Some(3),
        include_notification_count: Some(true),
        locale: Some("en-US".to_string()),
        sso: None,
        skip: None,
        skip_children: None,
        fetch_page_for_comment_id: None,
        include_config: None,
        includei10n: None,
        is_crawler: None,
        use_full_translation_ids: None,
        parent_id: None,
        search_text: None,
        hash_tags: None,
        user_id: None,
        custom_config_str: None,
        after_comment_id: None,
        before_comment_id: None,
        question_id: None,
        question_value: None,
    };

    let comments = get_comments_public(&configuration, params).await?;
    println!("Fetched {} comments", comments.comments.len());
    Ok(())
}
[inline-code-end]