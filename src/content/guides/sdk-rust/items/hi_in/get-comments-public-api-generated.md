req
tenantId
urlId

## पैरामीटर

| नाम | प्रकार | आवश्यक | विवरण |
|------|------|----------|-------------|
| tenant_id | String | हाँ |  |
| url_id | String | हाँ |  |
| page | i32 | नहीं |  |
| direction | models::SortDirections | नहीं |  |
| sso | String | नहीं |  |
| skip | i32 | नहीं |  |
| skip_children | i32 | नहीं |  |
| limit | i32 | नहीं |  |
| limit_children | i32 | नहीं |  |
| count_children | bool | नहीं |  |
| fetch_page_for_comment_id | String | नहीं |  |
| include_config | bool | नहीं |  |
| count_all | bool | नहीं |  |
| includei10n | bool | नहीं |  |
| locale | String | नहीं |  |
| modules | String | नहीं |  |
| is_crawler | bool | नहीं |  |
| include_notification_count | bool | नहीं |  |
| as_tree | bool | नहीं |  |
| max_tree_depth | i32 | नहीं |  |
| use_full_translation_ids | bool | नहीं |  |
| parent_id | String | नहीं |  |
| search_text | String | नहीं |  |
| hash_tags | Vec<String> | नहीं |  |
| user_id | String | नहीं |  |
| custom_config_str | String | नहीं |  |
| after_comment_id | String | नहीं |  |
| before_comment_id | String | नहीं |  |
| question_id | String | नहीं |  |
| question_value | i32 | नहीं |  |

## प्रतिक्रिया

रिटर्न करता है: `GetCommentsResponseWithPresencePublicComment`

## उदाहरण

[inline-code-attrs-start title = 'get_comments_public उदाहरण'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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