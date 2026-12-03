## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| create_hash_tag_body | models::CreateHashTagBody | 否 |  |

## 回應

回傳:[`CreateHashTagResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/create_hash_tag_response.rs)

## 範例

[inline-code-attrs-start title = 'add_hash_tag 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = AddHashTagParams {
    tenant_id: String::from("acme-corp-tenant"),
    create_hash_tag_body: Some(models::CreateHashTagBody {
        hash_tag: String::from("release-notes"),
    }),
};

let response: CreateHashTagResponse = add_hash_tag(&configuration, params).await?;
println!("Created hash tag: {:?}", response);
[inline-code-end]