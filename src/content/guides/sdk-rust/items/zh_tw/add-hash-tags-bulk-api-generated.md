## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| bulk_create_hash_tags_body | models::BulkCreateHashTagsBody | 否 |  |

## 回應

回傳:[`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/bulk_create_hash_tags_response.rs)

## 範例

[inline-code-attrs-start title = 'add_hash_tags_bulk 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = AddHashTagsBulkParams {
    tenant_id: String::from("acme-corp-tenant"),
    bulk_create_hash_tags_body: Some(models::BulkCreateHashTagsBody {
        tags: Some(vec![models::BulkCreateHashTagsBodyTagsInner {
            tag: String::from("rust"),
            tag_url_id: Some(String::from("rust)),
        }]),
    }),
};

let response = add_hash_tags_bulk(&configuration, params).await?;
println!("Created {} hashtags", response.results.len());
[inline-code-end]