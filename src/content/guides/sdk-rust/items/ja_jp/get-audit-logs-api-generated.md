## パラメータ

| 名前 | 型 | 必須 | 説明 |
|------|------|----------|-------------|
| tenant_id | String | はい |  |
| limit | i32 | いいえ |  |
| skip | i32 | いいえ |  |
| order | models::SortDir | いいえ |  |
| after | i64 | いいえ |  |
| before | i64 | いいえ |  |
| username | String | いいえ |  |
| ip | String | いいえ |  |
| crud_type | String | いいえ |  |
| resource_name | String | いいえ |  |
| target_id | String | いいえ |  |
| target | String | いいえ |  |
| include_managed_tenants | bool | いいえ |  |

## レスポンス

戻り値: [`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## 例

[inline-code-attrs-start title = 'get_audit_logs の例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
let params = GetAuditLogsParams {
    tenant_id: "acme-corp-tenant".to_string(),
    limit: Some(50),
    skip: Some(0),
    order: Some(models::SortDir::Desc),
    after: Some(1704067200000),
    before: Some(1706745600000),
    username: Some("admin@acme-corp.com".to_string()),
    ip: None,
    crud_type: Some("update".to_string()),
    resource_name: Some("user".to_string()),
    target_id: Some("usr_7f3a9b2c".to_string()),
    target: None,
    include_managed_tenants: Some(false),
};

let response: GetAuditLogsResponse = get_audit_logs(&configuration, params).await?;

for log in response.logs.iter() {
    println!("{}: {} {}", log.time, log.crud_type, log.resource_name);
}
[inline-code-end]