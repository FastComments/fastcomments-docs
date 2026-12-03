## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| url_id | String | 是 |  |
| sso | String | 否 |  |

## 回應

回傳:`CreateV1PageReact`

## 範例

[inline-code-attrs-start title = 'delete_v1_page_react 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let configuration = configuration::Configuration::default();

let params = DeleteV1PageReactParams {
    tenant_id: "acme-corp-tenant".to_string(),
    url_id: "news/article-12345".to_string(),
    sso: Some("eyJhbGciOiJIUzI1NiJ9.user-session-token".to_string()),
};

let deleted_page_reaction = delete_v1_page_react(&configuration, params).await?;
println!("Page reaction deleted: {:?}", deleted_page_reaction);
[inline-code-end]