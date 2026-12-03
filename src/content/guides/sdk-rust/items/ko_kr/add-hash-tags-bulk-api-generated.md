## 매개변수

| 이름 | 타입 | 필수 | 설명 |
|------|------|----------|-------------|
| tenant_id | String | 예 |  |
| bulk_create_hash_tags_body | models::BulkCreateHashTagsBody | 아니요 |  |

## 응답

반환값: [`BulkCreateHashTagsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/bulk_create_hash_tags_response.rs)

## 예제

[inline-code-attrs-start title = 'add_hash_tags_bulk 예제'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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