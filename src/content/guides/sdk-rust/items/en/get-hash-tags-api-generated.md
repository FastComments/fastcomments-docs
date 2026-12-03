## Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| tenant_id | String | Yes |  |
| page | f64 | No |  |

## Response

Returns: [`GetHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_hash_tags_response.rs)

## Example

[inline-code-attrs-start title = 'get_hash_tags Example'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = GetHashTagsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    page: Some(1.0),
};

let response: GetHashTagsResponse = get_hash_tags(&configuration, params).await?;

if let Some(hashtags) = response.hashtags {
    for tag in hashtags {
        println!("tag: {}, count: {}", tag.tag, tag.count.unwrap_or(0.0));
    }
}
[inline-code-end]
