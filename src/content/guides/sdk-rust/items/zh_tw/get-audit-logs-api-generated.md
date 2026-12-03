## 參數

| 名稱 | 類型 | 必填 | 說明 |
|------|------|----------|-------------|
| tenant_id | String | 是 |  |
| limit | i32 | 否 |  |
| skip | i32 | 否 |  |
| order | models::SortDir | 否 |  |
| after | i64 | 否 |  |
| before | i64 | 否 |  |
| username | String | 否 |  |
| ip | String | 否 |  |
| crud_type | String | 否 |  |
| resource_name | String | 否 |  |
| target_id | String | 否 |  |
| target | String | 否 |  |
| include_managed_tenants | bool | 否 |  |

## 回應

回傳:[`GetAuditLogsResponse`](https://github.com/FastComments/fastcomments-rust/blob/main/client/src/models/get_audit_logs_response.rs)

## 範例

[inline-code-attrs-start title = 'get_audit_logs 範例'; type = 'rust'; isFunctional = false; inline-code-attrs-end]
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