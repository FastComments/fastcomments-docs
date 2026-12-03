req
tenantId
urlId

## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| url_id | String | 예 |  |
| page | i32 | 아니오 |  |
| direction | models::SortDirections | 아니오 |  |
| sso | String | 아니오 |  |
| skip | i32 | 아니오 |  |
| skip_children | i32 | 아니오 |  |
| limit | i32 | 아니오 |  |
| limit_children | i32 | 아니오 |  |
| count_children | bool | 아니오 |  |
| fetch_page_for_comment_id | String | 아니오 |  |
| include_config | bool | 아니오 |  |
| count_all | bool | 아니오 |  |
| includei10n | bool | 아니오 |  |
| locale | String | 아니오 |  |
| modules | String | 아니오 |  |
| is_crawler | bool | 아니오 |  |
| include_notification_count | bool | 아니오 |  |
| as_tree | bool | 아니오 |  |
| max_tree_depth | i32 | 아니오 |  |
| use_full_translation_ids | bool | 아니오 |  |
| parent_id | String | 아니오 |  |
| search_text | String | 아니오 |  |
| hash_tags | Vec<String> | 아니오 |  |
| user_id | String | 아니오 |  |
| custom_config_str | String | 아니오 |  |
| after_comment_id | String | 아니오 |  |
| before_comment_id | String | 아니오 |  |
| question_id | String | 아니오 |  |
| question_value | i32 | 아니오 |  |

## 응답

반환값: `GetCommentsResponseWithPresencePublicComment`

## 예제

[inline-code-attrs-start title = 'get_comments_public 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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